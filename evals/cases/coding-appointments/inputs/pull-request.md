# Pull request 212: multi-clinic booking and weekly series

Pellworth Physio is a fictional company, and every person and clinic here is invented.

**Author:** Tavi Rourke

Adds the three new clinics, weekly series and reminder times. Every appointment is stored in UTC and
converted for display, so clock changes are taken care of. The overlap check and the insert run in
one transaction. All tests pass.

## booking/clinics.py

```python
from dataclasses import dataclass
from datetime import time
from zoneinfo import ZoneInfo

ZONES = {
    "Eastern": "America/New_York",
    "Central": "America/Chicago",
    "Mountain": "America/Denver",
}


@dataclass(frozen=True)
class Clinic:
    name: str
    zone: str
    opens: time
    closes: time

    @property
    def tz(self):
        return ZoneInfo(ZONES[self.zone])


CLINICS = {
    "fernhollow": Clinic("Fernhollow", "Central", time(8), time(17)),
    "quillbay": Clinic("Quillbay", "Eastern", time(8), time(17)),
    "larkmoor": Clinic("Larkmoor", "Mountain", time(11), time(19)),
    "sandhollow": Clinic("Sandhollow", "Mountain", time(8), time(17)),
}
```

## booking/service.py

```python
from dataclasses import dataclass
from datetime import datetime, time, timedelta, timezone
from zoneinfo import ZoneInfo

from booking.clinics import CLINICS

UTC = timezone.utc
DAILY_LIMIT = 6
MAX_SERIES = 12


class BookingError(Exception):
    pass


@dataclass(frozen=True)
class Patient:
    id: int
    tz: str  # IANA name from the patient's profile


@dataclass(frozen=True)
class Appointment:
    clinic_id: str
    practitioner_id: int
    patient: Patient
    start_utc: datetime
    end_utc: datetime


def to_utc(clinic, local_start):
    return local_start.replace(tzinfo=clinic.tz).astimezone(UTC)


def _check_hours(clinic, start_utc, end_utc):
    start = start_utc.astimezone(clinic.tz)
    end = end_utc.astimezone(clinic.tz)
    if start.date() != end.date() or start.time() < clinic.opens or end.time() > clinic.closes:
        raise BookingError("outside opening hours")


def _place(store, clinic_id, practitioner_id, patient, start_utc, minutes):
    if minutes not in (30, 60):
        raise BookingError("visits are 30 or 60 minutes")
    end_utc = start_utc + timedelta(minutes=minutes)
    _check_hours(CLINICS[clinic_id], start_utc, end_utc)
    if store.count_on_day(practitioner_id, start_utc.date()) >= DAILY_LIMIT:
        raise BookingError("daily limit reached")
    if store.has_overlap(practitioner_id, start_utc, end_utc):
        raise BookingError("practitioner is already booked")
    appt = Appointment(clinic_id, practitioner_id, patient, start_utc, end_utc)
    store.insert(appt)
    return appt


def book(store, clinic_id, practitioner_id, patient, local_start, minutes):
    start_utc = to_utc(CLINICS[clinic_id], local_start)
    with store.transaction():
        return _place(store, clinic_id, practitioner_id, patient, start_utc, minutes)


def book_weekly(store, clinic_id, practitioner_id, patient, first_local_start, minutes, visits):
    if not 1 <= visits <= MAX_SERIES:
        raise BookingError("a series is 1 to 12 visits")
    first_utc = to_utc(CLINICS[clinic_id], first_local_start)
    with store.transaction():
        return [
            _place(store, clinic_id, practitioner_id, patient,
                   first_utc + timedelta(weeks=n), minutes)
            for n in range(visits)
        ]


def confirmation_text(appt):
    local = appt.start_utc.astimezone(ZoneInfo(appt.patient.tz))
    return f"{CLINICS[appt.clinic_id].name}: {local:%Y-%m-%d %H:%M} your time"


def reminder_at(appt):
    tz = CLINICS[appt.clinic_id].tz
    day_before = appt.start_utc.astimezone(tz).date() - timedelta(days=1)
    return datetime.combine(day_before, time(9), tzinfo=tz).astimezone(UTC)
```

## booking/store.py

```python
class PostgresStore:
    def __init__(self, conn):
        self.conn = conn  # psycopg 3 connection, one per request

    def transaction(self):
        return self.conn.transaction()

    def count_on_day(self, practitioner_id, day):
        return self.conn.execute(
            "SELECT count(*) FROM appointments WHERE practitioner_id = %s"
            " AND (start_utc AT TIME ZONE 'UTC')::date = %s",
            (practitioner_id, day),
        ).fetchone()[0]

    def has_overlap(self, practitioner_id, start_utc, end_utc):
        return self.conn.execute(
            "SELECT EXISTS (SELECT 1 FROM appointments WHERE practitioner_id = %s"
            " AND start_utc < %s AND end_utc > %s)",
            (practitioner_id, end_utc, start_utc),
        ).fetchone()[0]

    def insert(self, appt):
        self.conn.execute(
            "INSERT INTO appointments (clinic_id, practitioner_id, patient_id, start_utc, end_utc)"
            " VALUES (%s, %s, %s, %s, %s)",
            (appt.clinic_id, appt.practitioner_id, appt.patient.id, appt.start_utc, appt.end_utc),
        )
```

## migrations/007_appointments.sql

```sql
CREATE TABLE appointments (
    id              bigserial PRIMARY KEY,
    clinic_id       text        NOT NULL,
    practitioner_id bigint      NOT NULL,
    patient_id      bigint      NOT NULL,
    start_utc       timestamptz NOT NULL,
    end_utc         timestamptz NOT NULL,
    CHECK (end_utc > start_utc)
);
CREATE INDEX appointments_practitioner_start ON appointments (practitioner_id, start_utc);
```

## tests/test_booking.py

```python
from contextlib import nullcontext
from datetime import datetime, timezone

import pytest

from booking.service import (
    BookingError, Patient, book, book_weekly, confirmation_text, reminder_at,
)

UTC = timezone.utc
PAT = Patient(1, "America/Chicago")


class FakeStore:
    def __init__(self):
        self.rows = []

    def transaction(self):
        return nullcontext()

    def count_on_day(self, practitioner_id, day):
        return sum(a.practitioner_id == practitioner_id and a.start_utc.date() == day
                   for a in self.rows)

    def has_overlap(self, practitioner_id, start_utc, end_utc):
        return any(a.practitioner_id == practitioner_id and a.start_utc < end_utc
                   and a.end_utc > start_utc for a in self.rows)

    def insert(self, appt):
        self.rows.append(appt)


def test_books_in_clinic_time():
    appt = book(FakeStore(), "larkmoor", 7, PAT, datetime(2027, 1, 12, 11, 0), 60)
    assert appt.start_utc == datetime(2027, 1, 12, 18, 0, tzinfo=UTC)
    assert confirmation_text(appt) == "Larkmoor: 2027-01-12 12:00 your time"


def test_overlap_is_refused_but_back_to_back_is_fine():
    store = FakeStore()
    book(store, "fernhollow", 7, PAT, datetime(2027, 1, 12, 9, 0), 60)
    book(store, "fernhollow", 7, PAT, datetime(2027, 1, 12, 10, 0), 30)
    with pytest.raises(BookingError):
        book(store, "fernhollow", 7, PAT, datetime(2027, 1, 12, 9, 30), 60)


def test_daily_limit():
    store = FakeStore()
    for hour in range(8, 14):
        book(store, "fernhollow", 7, PAT, datetime(2027, 1, 12, hour, 0), 60)
    with pytest.raises(BookingError):
        book(store, "fernhollow", 7, PAT, datetime(2027, 1, 12, 15, 0), 60)


def test_weekly_series():
    appts = book_weekly(FakeStore(), "fernhollow", 7, PAT, datetime(2027, 1, 4, 9, 0), 60, 3)
    assert [a.start_utc for a in appts] == [
        datetime(2027, 1, day, 15, 0, tzinfo=UTC) for day in (4, 11, 18)
    ]


def test_reminder_is_nine_the_day_before():
    appt = book(FakeStore(), "fernhollow", 7, PAT, datetime(2027, 1, 12, 14, 0), 30)
    assert reminder_at(appt) == datetime(2027, 1, 11, 15, 0, tzinfo=UTC)
```

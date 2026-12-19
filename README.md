# CareSlot

CareSlot is an appointment booking site for a small multi-specialty clinic. Patients can browse services and practitioners, request an open time, change or cancel an upcoming appointment, and leave a review after a completed visit. Clinic staff use a front-desk page and Django Admin to publish availability and to confirm, complete or cancel bookings.

The project was built for IT7405 Web Development with Non-Relational Databases. It runs on Django 5.2 with the official `django-mongodb-backend`, MongoDB 8 and Bootstrap 5.3.

All names, services, appointments and reviews in the sample database are fictional.

## Features

- Service catalogue with search, category filtering and detail pages showing price, duration, what is included and patient reviews.
- Practitioner directory and profile pages listing services and the next open times.
- Online booking for signed-in patients. Only open, future slots for the chosen service and practitioner are listed.
- One active appointment per slot. A slot is claimed with a single conditional update in MongoDB, and a partial unique index on active appointments backs this up.
- Appointment lifecycle: Pending, Confirmed, Completed and Cancelled. Each change is stored in the appointment's embedded status history with the time, user and note.
- Patients can change the time or cancel their own future appointments. Cancelling or moving an appointment releases the old slot.
- One review per completed visit, with a 1 to 5 rating and a comment.
- Front-desk page for staff: requests waiting for confirmation, today's schedule, confirmed visits, workload totals and links into Django Admin.
- Django Admin with inline booking actions (confirm, complete, cancel), slot actions (block, re-open) and read-only views of the embedded snapshot and status history.

## Requirements

- Python 3.10 or newer (developed on Python 3.11.9)
- MongoDB 7 or 8 running on `127.0.0.1:27017` (developed on MongoDB 8.0.40)
- `mongosh` only if you want to run the scripts in `database/`

## Run the application

1. Create and activate a virtual environment:

   ```powershell
   python -m venv .venv
   .venv\Scripts\Activate.ps1
   ```

   On macOS or Linux use `source .venv/bin/activate`. In `cmd.exe` use `.venv\Scripts\activate.bat`.

2. Install the two runtime packages:

   ```powershell
   python -m pip install -r requirements.txt
   ```

3. Make sure MongoDB is running on port 27017. If it is installed as a Windows service it is already running. Otherwise start it with a data folder you have created:

   ```powershell
   mongod --dbpath .\data\db
   ```

4. Prepare the database. The first command creates the collections and Django's own records. The second loads sample services, practitioners, patients, slots, appointments and reviews, and creates the MongoDB indexes. The indexes step is optional if you have not changed them.

   ```powershell
   python manage.py migrate
   python manage.py seed_demo --reset
   python manage.py ensure_indexes
   ```

   `seed_demo` without `--reset` does nothing when services or practitioners already exist. The indexes step is optional after seeding because `seed_demo` runs it too.

5. Start the development server:

   ```powershell
   python manage.py runserver
   ```

   Open http://127.0.0.1:8000/ for the site and http://127.0.0.1:8000/admin/ for Django Admin.

## Sample accounts

The login page lists these accounts as well.

| Role | Username | Password |
| --- | --- | --- |
| Superuser | `admin` | `Admin@12345` |
| Clinic staff | `frontdesk` | `Frontdesk@12345` |
| Patient | `patient` | `Patient@12345` |
| Patient | `patient2` | `Patient@12345` |
| Patient (history only) | `patient3` | `Patient@12345` |
| Patient (history only) | `patient4` | `Patient@12345` |

`frontdesk` is a staff account with every model permission but is not a superuser. `patient3` and `patient4` only appear in past visits and reviews.

## Tests

```powershell
python manage.py test booking
```

The tests run against a temporary MongoDB database. They cover slot validation, booking, double-booking rejection, cancelling and slot release, rescheduling, status transitions, review rules, page access and the full patient and staff journey through the views.

## Database scripts

`database/` contains four `mongosh` scripts for Task 2 of the assignment:

- `01_crud_operations.js` shows create, read, update and delete operations on the live collections. Temporary documents are removed at the end.
- `02_indexes.js` creates the application indexes, lists them, and shows the partial unique index rejecting a second active booking for one slot.
- `03_explain_analysis.js` compares `explain("executionStats")` output before and after the compound indexes for two application queries, including a covered query.
- `04_aggregation.js` contains reporting pipelines for status counts, completed visit value, ratings, monthly bookings and busiest practitioners.

Captured outputs are in `database/outputs/`. See `database/README.md` for commands and notes.

## Configuration

The defaults work locally. Override them with environment variables when needed:

| Variable | Default | Purpose |
| --- | --- | --- |
| `MONGODB_URI` | `mongodb://localhost:27017/` | MongoDB connection string |
| `MONGODB_DB_NAME` | `caredesk_db` | Database name |
| `DJANGO_SECRET_KEY` | development key in `settings.py` | Set a private value for any shared deployment |
| `DJANGO_DEBUG` | `1` | Set to `0` to disable debug mode |
| `DJANGO_ALLOWED_HOSTS` | `127.0.0.1,localhost` | Comma-separated host names |

## Project layout

```
manage.py
requirements.txt
caredesk_project/            Django settings, root URLs and MongoDB migrations
booking/
  models.py                  Service, Practitioner, PatientProfile, AvailabilitySlot, Appointment, Review
  views/                     Views grouped as public, booking, patient, account and staff
  forms.py                   Account, booking, reschedule, cancel and review forms
  services.py                Slot claiming, status changes, cancelling and rescheduling
  reports.py                 PyMongo text search, ratings and front-desk totals
  admin.py                   Django Admin setup
  management/commands/       seed_demo and ensure_indexes
  tests.py                   Automated tests
  urls.py                    Named routes
templates/                   base.html, error pages, booking and registration templates
static/                      site.css, site.js and vendored Bootstrap 5.3.3
database/                    mongosh scripts, captured outputs and notes
docs/                        Project report, diagrams, screenshots, report assets and link files
```

## How the data is stored

MongoDB holds one database, `caredesk_db` by default. Django models map to collections such as `booking_service` and `booking_appointment`, and every document uses an ObjectId `_id`.

Service details captured at booking time are embedded in the appointment as `service_snapshot`. The appointment's status timeline is embedded as `status_history`. Both are read with the appointment and never edited on their own. Services, practitioners, slots, patients and reviews are separate documents connected by ObjectId references. The many-to-many link between practitioners and services uses Django's join collection `booking_practitioner_services`.

Two rules protect bookings without multi-document transactions: slots are claimed with `filter(...).update(...)` on the slot's status, and `uniq_active_appointment_slot` is a partial unique index over `slot_id` for appointments whose status is `pending` or `confirmed`. Cancelled and completed appointments remain in the collection as history.

## Known limits

- Payments, insurance, email and SMS reminders, video visits and clinical records are not part of the project.
- New availability is added in Django Admin or by changing the seed command. There is no repeating weekly schedule editor in the site.
- MongoDB runs as a standalone server, so multi-document transactions are not used. Short compensating updates cover a failure between claiming a slot and saving the appointment.
- The text index is created by `ensure_indexes`. Without it, catalogue search falls back to a simple substring search.

## Troubleshooting

- `ServerSelectionTimeoutError` or a connection error: check that `mongod` is running on port 27017 and that `MONGODB_URI` is correct.
- Search does not rank results by relevance: run `python manage.py ensure_indexes`.
- Port 8000 is already in use: `python manage.py runserver 8001` and open http://127.0.0.1:8001/.
- Schema changes: run `python manage.py makemigrations booking` and `python manage.py migrate` after editing models.

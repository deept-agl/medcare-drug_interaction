# MedCare: healthcare records and drug interaction alerts (Java JSP + MySQL + Python)

**An academic healthcare project: one central record of each patient's history and prescriptions, with alerts when a newly prescribed medicine may interact badly with what the patient already takes.** Java servlets and JSP on MySQL, with Python scripts to load public drug and side-effect datasets.

> This is an archived university project, kept for reference. The code and documents are here as they were built.

---

## What this project does

Patients often see several doctors, and no single doctor sees every medicine they take. MedCare's idea:

- **Admin module:** register doctors and sync hospital data to a central server.
- **Doctor module:** log in, register patients, record diagnoses and prescriptions, and get an alert when a prescribed medicine has a known adverse reaction with the patient's current medicines.
- **Patient module:** register and keep medical history and prescriptions in one place.
- **Drug data layer:** Python scripts load public drug datasets (SIDER, STITCH, PubChem and others listed in `Thesis Files/Drug Database links.txt`) into MySQL for interaction lookups.

## Architecture

```mermaid
flowchart LR
    A["Admin"] --> W
    D["Doctor"] --> W
    P["Patient"] --> W
    W["medcare.war<br/>Java servlets + JSP<br/>adminreg · docreg · login · patientreg · medreaction"] --> DB[("MySQL: medcare<br/>admin · doctor · patient<br/>medicines · reaction")]
    SRC["Public drug datasets<br/>SIDER · STITCH · PubChem"] --> PY["Python loaders<br/>database_parser.py · xsd_parse_s.py"] --> DB
    W -->|"medreaction: check new prescription"| ALERT["Interaction alert"]
```

## What's in the repo

| Path | What it is |
|---|---|
| `Thesis Files/medcare.sql` | MySQL schema: `admin`, `doctor`, `medicines`, `patient`, `reaction` |
| `Thesis Files/medcare.war` (and `medcare (1).war`, `MedCare2.war`) | The web app build: servlets in `com.ieee.*` and JSP pages |
| `Thesis Files/database_parser.py` | Loads a `$`-separated drug list into `drug_product` (Python 2, `MySQLdb`) |
| `Thesis Files/xsd_parse_s.py` | Converts XSD/XML drug data (Python 2, `lxml`) |
| `modules/` | MySQL table definition files (`.frm`) for the modules |
| `Thesis Files/*.docx`, `Data Flow Diagram.*` | Project report, plan, introduction and data-flow diagram |
| `References/` | Research papers on adverse drug reactions used for the thesis |

## Prerequisites (to run it locally)

- MySQL 5.x or 8.x
- Apache Tomcat 8 or 9 with Java 8
- Python 2.7 with `MySQLdb` and `lxml`, only if you want to reload drug data

## Setup

```bash
git clone https://github.com/deept-agl/medcare-drug_interaction.git
cd "medcare-drug_interaction/Thesis Files"
```

1. Create the database and tables:
   ```bash
   mysql -u <user> -p -e "CREATE DATABASE medcare"
   mysql -u <user> -p medcare < medcare.sql
   ```
2. Deploy the web app: copy `medcare.war` into Tomcat's `webapps/` folder and start Tomcat. The app is served at `http://localhost:8080/medcare/`.
3. Optional, load drug names: edit `database_connector()` in `database_parser.py` with **your own** MySQL host, user and password, then run `python database_parser.py` and give it the path to a `$`-separated drug file.

The database connection settings of the web app are compiled into the WAR, so you may need to create a MySQL user matching what the app expects, or rebuild from source.

## Expected output

An admin can register a doctor. A doctor can log in, register a patient and add a prescription. If a medicine in the new prescription has a reaction entry with one already prescribed, the app shows an alert.

## Troubleshooting

| Problem | Fix |
|---|---|
| Tomcat shows a database connection error | Check MySQL is running, the `medcare` database exists, and the app's DB user can log in. |
| `ImportError: MySQLdb` | The scripts are Python 2. Use Python 2.7 with `mysqlclient`/`MySQL-python`, or port them to Python 3 with `pymysql`. |

## Cleanup

`DROP DATABASE medcare;` and remove `medcare.war` and the `medcare/` folder from Tomcat's `webapps/`.

> Academic project for learning. Not a medical device and not for clinical use.
## More from DeeptiBuilds

I build real Snowflake, data engineering and Gen AI projects every week and share the code here.

[![YouTube](https://img.shields.io/badge/YouTube-@DeeptiBuilds-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@DeeptiBuilds)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Deepti%20Agrawal-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/deeptiagrawal29)
[![Medium](https://img.shields.io/badge/Medium-Articles-000000?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@deepti.agl2912)

If this helped, a ⭐ on the repo helps other people find it.

# drugs-to-avoid-frontend

Frontend for Drugs to Avoid, an app listing the drugs that the French journal [Prescrire](https://www.prescrire.org/) recommends avoiding because their risks outweigh their benefits. The backend is in a separate repository: [drugs-to-avoid-backend](https://github.com/olcasais/drugs-to-avoid-backend).

Built with Angular 17 and Angular Material, available in Spanish and English. For each drug it shows its indication, a suggested alternative, why it should be avoided and any safety alerts issued by AEMPS, the Spanish medicines agency. From the admin panel you can add and edit drugs, their translations and their alerts.

<p align="center">
  <img src="https://github.com/user-attachments/assets/96ac00e8-8116-493b-a459-5e4d3a46a3e3" width="680" alt="Drug list with filters by name, ATC code and indication">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/4990ed6e-22fb-49a0-b2e6-e124188021b3" width="560" alt="Drug search: indication, suggested alternative, reasons to avoid it and safety alerts">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/89505230-5b9f-4aac-ba5f-598820f68bcc" width="560" alt="Admin panel: editing a drug in Spanish and English">
  <img src="https://github.com/user-attachments/assets/580b2dca-9811-4202-a476-d6f3e4eda4e3" width="170" alt="Editing a drug on mobile">
</p>

## Running locally

Requires Node.js 18.13 or later and a running backend. Set the API URL in `src/app/environments/enviroment.ts` (`dtaUrl`).

```bash
git clone https://github.com/olcasais/drugs-to-avoid-frontend.git
cd drugs-to-avoid-frontend
npm install
npm start
```

Then open <http://localhost:4200>.

## Deploying with Apache on Windows

Apache itself is not included in the repository.

1. Download Apache httpd 2.4.60 Win64 (VS17) from [Apache Lounge](https://www.apachelounge.com/download/) and extract it to `C:/Apache24`. I used `httpd-2.4.60-240701-win64-VS17.zip`.
2. Copy `httpd.conf` and `extra/httpd-vhosts.conf` from `distribuibles/Apache24/conf/`. There is one virtual host per language: `es.dta.com` and `en.dta.com`.
3. Build with `ng build --localize` and copy the `es-ES` and `en-US` folders from `dist/angular-test-workspace/` into `C:/Apache24/htdocs/`.

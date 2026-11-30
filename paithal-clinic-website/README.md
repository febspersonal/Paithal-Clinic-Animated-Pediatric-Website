# Paithal Clinic Website

A responsive, single-page website for Paithal Clinic, based on the clinic information in the existing `Deepthi-D-Nair/PAITHALCLINIC` repository and the visual reference supplied in the brief.

## Design direction

- Warm ivory, sage and soft green palette inspired by the reference website.
- Child-friendly garden illustration, organic section curves and rounded service cards.
- Clear sections for the clinic, doctor, services, hours, location and contact.
- Responsive navigation and subtle reveal-on-scroll transitions.

## Run locally

This is a static website with no build step or package installation required.

1. Download or clone the repository.
2. Open `index.html` in a browser, or run a local server from this folder:

   ```bash
   python -m http.server 8000
   ```

3. Visit `http://localhost:8000`.

## Clinic information used

- Paithal Clinic, Cherthala, Alappuzha, Kerala
- Dr. Neethu Mohan — MBBS, DNB (Paediatrics)
- Registration number: 49862
- Clinic hours: Monday–Saturday, 5:00 PM–7:00 PM; Sunday closed
- Phone: +91 85472 25042
- Address: East of Town LP School, Chakkarakulam, Cherthala, Kerala – 688524
- Current practice: We One Hospital, Kavunkal (morning consultations 9:30 AM–1:00 PM)
- Previous experience: KVM Hospital, Poochakal Medical Center, Rishiram Hospital

## Publish with GitHub Pages

The repository includes a GitHub Actions workflow at `.github/workflows/deploy.yml`.

1. Create a GitHub repository named `paithal-clinic`.
2. Upload these project files to the repository's `main` branch.
3. In **Settings → Pages**, set the build and deployment source to **GitHub Actions**.
4. Push a commit (or run the workflow manually from the **Actions** tab).
5. GitHub Pages will publish the site at `https://<github-username>.github.io/paithal-clinic/`.

## Notes before launch

- The doctor portrait is loaded from the image URL already referenced in the existing clinic repository. A local SVG fallback is included if the remote image is unavailable.
- The appointment action currently calls the clinic phone number. No online booking backend or appointment form was specified in the source repository.
- Please verify the clinic's phone number, timings, address, registration number and current-practice details before publishing.

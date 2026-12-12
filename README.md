# HKDSE Physics KMS — GitHub Pages Resources Pack

## Included Files
- `index.html` — Complete browser-only HKDSE Physics KMS web app (Light/Dark mode, Class/Form PDF & ZIP export, Real/Demo/Hidden student name privacy mode, Bulk Edit upload toolbar, and built-in Teacher Guide page).
- `HKDSE_Physics_KMS_Teacher_Mark_Input_Template.xlsx` — Styled 3-sheet Excel mark-input template (`KMS_Marks_Input`, `Teacher_Guide`, `Topic_Keywords_Ref`).

## Deployment Instructions (for Antigravity / GitHub Pages)
1. Place both `index.html` and `HKDSE_Physics_KMS_Teacher_Mark_Input_Template.xlsx` in the **same root folder** of your GitHub repository.
2. Keep the exact filename `HKDSE_Physics_KMS_Teacher_Mark_Input_Template.xlsx` so the in-app **Download Suggested Excel Template (.xlsx)** buttons fetch the styled workbook directly from GitHub Pages.
3. Commit and push to `main` (or your configured GitHub Pages branch), and enable **Settings → Pages → Deploy from a branch (`main` / `/ (root)`)**.

## Data Compatibility
- Preserves the exact IndexedDB database name (`hkdse_physics_kms_browser_only_v1`) and all 13 object stores.
- All student marks stay in the teacher's local browser IndexedDB and are never uploaded to any server.

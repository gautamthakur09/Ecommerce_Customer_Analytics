# Contributing

Thank you for contributing to the Olist Ecommerce Customer Analytics project.

## Before You Start

- Install Microsoft Power BI Desktop.
- Open `Olist_Ecommerce_Customer_Analytics.pbix` and confirm that it refreshes locally.
- Review `DAX_Formulas.md` before changing calculations or report logic.
- Do not commit source credentials, private access tokens, or personal data.

## Fork the Repository

1. Open the repository on GitHub and select **Fork**.
2. Clone your fork:

   ```bash
   git clone https://github.com/<your-username>/Ecommerce_Customer_Analytics.git
   cd Ecommerce_Customer_Analytics
   ```

3. Add the upstream repository:

   ```bash
   git remote add upstream https://github.com/gautamthakur09/Ecommerce_Customer_Analytics.git
   git fetch upstream
   ```

## Create a Branch

Create a focused branch for every change:

```bash
git switch -c docs/update-dax-reference
```

Use a descriptive prefix such as `feature/`, `fix/`, or `docs/`.

## Make Changes

Keep changes scoped to the issue or feature:

- Update the PBIX file for report, model, visual, or data changes.
- Update `DAX_Formulas.md` whenever DAX or Power Query formulas change.
- Export updated screenshots after a report layout or visual change.
- Keep Markdown formatting clean and verify all relative links.
- Do not add credentials or secrets.

For complex PBIX changes, include a short summary of:

- Changed report pages or visuals
- New or modified DAX measures
- Model relationship changes
- Power Query transformations
- Validation performed

## Commit Your Work

Keep commits small and use an imperative conventional commit message:

```bash
git add README.md CONTRIBUTING.md DAX_Formulas.md
git commit -m "docs: clarify RFM formula reference"
```

Suitable prefixes include `docs:`, `fix:`, `feature:`, and `chore:`.

Before committing, review the diff:

```bash
git diff --stat
git diff -- README.md CONTRIBUTING.md
```

## Push and Submit a Pull Request

Push the branch to your fork:

```bash
git push origin docs/update-dax-reference
```

Then open a pull request against `gautamthakur09/Ecommerce_Customer_Analytics:main`.

Your pull request should include:

- A concise description of the change
- The report page or formula affected
- Before/after screenshots for visual changes
- Data refresh or validation steps performed
- Known limitations or follow-up work

Keep the branch synchronized with upstream when requested:

```bash
git fetch upstream
git rebase upstream/main
git push --force-with-lease origin docs/update-dax-reference
```

# Meand — website development workflow

Production: https://meand.world/
Production branch: `main` (GitHub Pages).
Development branch: `development`.

## Iterate locally first
- Check out `development` and use a local working tree for design edits. Do not edit `main` directly.
- Start the preview from the repository root with `python3 -m http.server 4173 --bind 127.0.0.1`. Open http://127.0.0.1:4173/ in the development browser. This is a local preview, not a public staging URL.
- Keep the preview running during an active local development session. Show actual browser previews or screenshots where possible; use desktop and mobile widths, and test relevant interactions. Do not claim browser verification without performing it.
- Iterate without committing or pushing every small change. Checkpoint to `development` only when useful or requested.
- If working in a remote chat without a local checkout, use the development branch for staged changes and disclose preview limitations.

## Publish only with explicit user approval
- Never push, merge, or deploy production changes until Dennis explicitly requests publication.
- When approved, review the diff against `main`, check HTML/JavaScript and relevant browser interactions, then open a pull request from `development` to `main` and merge only the approved changes.
- Verify the GitHub Pages deployment and public URL. Report any unverified behavior.
- Keep production DNS and hosting settings intact; do not modify them during design iteration.

## Site-specific constraints
The homepage is index.html; Traverse is traverse/index.html. Preserve the encrypted invitation, existing access phrase, logo geometry, navigation, old redirects, and animations. Never publish decrypted invitation content or credentials. Test the entrance and reveal in a real browser using the user's existing phrase, without recording it in logs or source. Keep the original CNAME unchanged.
The shared project navigation links to https://meand.world/, https://irrationalmaterial.space/, and https://powderbunnies.com/. In local development, these absolute links may open the live sites. Do not edit Powder Bunnies without an explicit request.

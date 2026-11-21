# kyranstar.github.io

Serves Google's Firebase sign-in helper for [Chess Trainer](https://kyranstar.github.io/chess-trainer/)
(source: [kyranstar/chess-trainer](https://github.com/kyranstar/chess-trainer), ADR-063).

Firebase's redirect sign-in needs its helper on the same origin as the app in Safari 16.1+,
Firefox 109+ and Chrome 115+ ("self-host the helper code",
https://firebase.google.com/docs/auth/web/redirect-best-practices). The app lives at
`/chess-trainer/` on this origin, so the helper is served here, under `/__/auth/` and
`/__/firebase/init.json`, copied from `chess-trainer-983d4.firebaseapp.com`.

Google asks for these files to be re-synced periodically. The workflow in
`.github/workflows/sync-auth-helper.yml` downloads them every week and commits any change, so
nobody has to. No data and no secrets live here; the Firebase web config is public by design.

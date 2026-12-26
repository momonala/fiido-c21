# Fiido C21

`FiidoRide/ios-app` (my own app) and `FiidoRideApp` (the version shared with other C21 owners) are separate repos with mostly the same code.

## Keep the two apps in sync

- Make every app change in both, with the same code, names and commit message, unless I say otherwise or it only concerns one of the differences below.
- Build both before calling a change done.
- Deliberate differences, not to be synced:
  - `FiidoRide` only: ride upload, rebuilt rides and `FiidoConvert`.
  - `FiidoRideApp` only: choosing a bike from a list, metric or imperial units, a serial typed in by hand (`FiidoRide` sets it at build time) and the privacy manifest.
  - Name, bundle ID, icon, version and build number.
- If a change would add a new difference, ask first.
- To see how they differ: `diff -r FiidoRide/ios-app/FiidoRide FiidoRideApp/FiidoRideApp`, and the same for `FiidoKit` (add `-x .build -x build`).

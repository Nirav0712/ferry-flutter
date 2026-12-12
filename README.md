# A Flutter take on ferry boarding check

Matches passengers to their booking at the gangway. Built for Flutter in Dart.

A quick capture at boarding, matched to the ticket photo, with a crew override for failures.

Biometrics are handled by the FaceOnLive engine; this repo is mostly glue around it.

## Build and run

1. Run `flutter pub get`.
2. Check the path to the plugin in `pubspec.yaml`.
3. Run `flutter run` on a phone. The camera doesn't work in the simulator.

## Files

- `lib/main.dart`
- `pubspec.yaml`

## A few caveats

The gallery lives on the device, so enrolled faces are gone after an uninstall.

## See also

For the full pipeline there's a reference agent at https://github.com/faceonlive/idv-agent that does document, face and liveness together.

Happy to take fixes — open an issue if something looks off.

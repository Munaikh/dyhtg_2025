# DYHTG 2025 · Navigation prototype

An early Flutter build from the DYHTG 2025 hackathon. It wires up three tabs
with Bart's adaptive navigation bar. The Home, Library, and Profile screens
each show a colour-coded placeholder.

<a href="docs/media/home.png"><img src="docs/media/home.png" width="195" alt="Mobile web preview with Home selected and Library and Profile in the bottom navigation bar"></a>

[Watch the navigation walkthrough](docs/media/navigation-demo.mp4) ·
[Explore the separate Unbounded event-discovery app](https://github.com/Munaikh/unbounded)

## Run the prototype

Use Flutter with Dart 3.9.2 or later. To preview the navigation in Chrome, pass
local placeholder values for the Supabase configuration.

```sh
flutter pub get
flutter run -d chrome \
  --dart-define=BACKEND_URL=http://127.0.0.1:54321 \
  --dart-define=SUPABASE_TOKEN=local-demo-placeholder
```

The three tabs work without a running backend.

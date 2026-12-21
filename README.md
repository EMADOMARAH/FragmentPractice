# Tabbed Android fragments

Switch between cars, food and football in a three-tab Android example.

## How it works

A pager adapter uses the selected position to look up a fragment and its tab title. Keep the fragment and title arrays in the same order when adding a page.

**Android / Java** · [MainActivity.java](app/src/main/java/com/example/fragmentpractice/MainActivity.java) · [CarsFragment.java](app/src/main/java/com/example/fragmentpractice/Fragments/CarsFragment.java) · [FootballFragment.java](app/src/main/java/com/example/fragmentpractice/Fragments/FootballFragment.java)

## Run locally

This snapshot includes [the app module](app/build.gradle) but lacks the root Gradle build and wrapper. Restore the original project files or import the module into a compatible Android project before syncing and running it.

## Try it

Swipe through all three pages and return by tapping the first tab. Verify that each title matches its content after navigation.

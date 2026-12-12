# VedAstro Ephemeris · Orbital Elements, Nodes & Apsides

Get Keplerian elements, ascending and descending nodes, periapsis, apoapsis, or orbital distance extremes. Each example uses an official VedAstro SDK and runs on the public API free tier.

[Open the API builder](https://vedastro.org/Swiss-Ephemeris-Keplerian-Orbital-Elements-Free-API-Builder.html) · [Python index](https://github.com/VedAstro/VedAstro.Ephemeris.Python) · [Node.js index](https://github.com/VedAstro/VedAstro.Ephemeris.NodeJS)

## Pick a scenario

| Scenario | What it answers | What to read |
| --- | --- | --- |
| `draw-the-orbit` | What numbers do I need to draw a simple Mars orbit diagram? | Read elements for the size, shape, and tilt of the orbit. |
| `compare-earth` | How do Earth's orbital elements compare with those of Mars? | Compare the semimajor axis, eccentricity, and inclination in elements. |
| `distance-range` | What is the modeled distance range for Mars? | Read the minimum, maximum, and current distance in AU. |

For the first scenario, the SDK calls `EphemerisOrbit` with the following parameters. Edit [scenarios.json](scenarios.json) to try your own inputs. Times with a trailing `Z` are in UTC.

```json
{
  "time": "2000-01-01T12:00:00Z",
  "objectName": "Mars",
  "operation": "Elements",
  "center": "Auto",
  "method": "Mean"
}
```

## Run it with an SDK

Run the commands from this repository. Replace `draw-the-orbit` with any scenario name from the table. The scripts print the relevant fields from the response.

### Python

Use Python 3.10 or later. Activate a virtual environment before installing.

```sh
python -m pip install -r requirements.txt
python run.py draw-the-orbit
```

### Node.js

Use Node.js 22 or later.

```sh
npm ci
node run.cjs draw-the-orbit
```

### Java

Use JDK 21 and Git. Set `JAVA_HOME` to your JDK. On Windows, enter `.sdk-java`, run `.\mvnw.cmd -DskipTests package`, then return to the example directory for the `java` command.

```sh
git clone https://github.com/VedAstro/VedAstro.Java.git .sdk-java
git -C .sdk-java checkout --detach ecc37ecdf4f4ecfe9f05a39e83f929fea062ca5d
(cd .sdk-java && ./mvnw -DskipTests package)
java --class-path .sdk-java/target/vedastro-1.0.0.jar Run.java draw-the-orbit
```

### Go

Use Go 1.26 or later.

```sh
go mod download
go run . draw-the-orbit
```

### Dart

Use Dart 3 and Git.

```sh
dart pub get
dart run run.dart draw-the-orbit
```

### PHP

Use PHP 8.1 or later with the OpenSSL extension enabled and Git.

```sh
git clone https://github.com/VedAstro/VedAstro.PHP.git .sdk-php
git -C .sdk-php checkout --detach 03a0ae047fdf0038aae6c9b1385970cabccc7ee1
php run.php draw-the-orbit
```

When running many scenarios on the free tier, pause if the API reports HTTP 429.

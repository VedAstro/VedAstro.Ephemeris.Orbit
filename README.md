# ☀️ Orbital Elements & Distances · VedAstro Ephemeris

![Two relative-size orbital ellipses for Earth and Mars, drawn from example data](./docs/example.png)

Draw orbits from semi-major axis and eccentricity. Compare planets and read distance ranges.

**[Try the API builder ↗](https://vedastro.org/Swiss-Ephemeris-Keplerian-Orbital-Elements-Free-API-Builder.html)** · [Pick a scenario](#-pick-a-scenario) · [Run an example](#-run-an-example) · [Read a result](#-read-a-result)

## What do the elements of an orbit describe?

The semimajor axis sets an orbit’s size, eccentricity describes its shape, and inclination describes its tilt relative to a reference plane. A node is a crossing of that plane. An apsis marks a nearest or farthest point relative to the orbital center. [Swiss Ephemeris orbital elements, nodes and apsides](https://www.astro.com/swisseph/swephprg.htm#apsides-and-nodes-kepler-elements-and-orbital-periods).

### Illustrating a planetary orbit

Use Elements to label the shape and tilt in an orbital diagram. Choose NodesAndApsides to locate the characteristic points. Record the epoch, center and choice of mean or osculating elements with the figure. Osculating elements describe the instantaneous orbit, so their values can change between epochs.

For a production integration, see [API pricing and key purchase options](https://vedastro.org/Developer-API-Pricing.html).

## 🚀 Run an example

Clone this repo, then run either set of commands from its root. The examples use the official SDKs and work on the public free tier. Pick any scenario name from the list below.

**Python 3.10+** · Activate a virtual environment before installing.

```sh
python -m pip install -r requirements.txt
python run.py draw-the-orbit
```

**Node.js 22+**

```sh
npm ci
node run.cjs draw-the-orbit
```

The same scenarios also run in [Java, Go, Dart, and PHP](#-more-sdks).

## 🎯 Pick a scenario

1. **What numbers do I need to draw a simple Mars orbit diagram?**
   Run `draw-the-orbit`. Read elements for the size, shape, and tilt of the orbit.

2. **How do Earth's orbital elements compare with those of Mars?**
   Run `compare-earth`. Compare the semimajor axis, eccentricity, and inclination in elements.

3. **What is the modeled distance range for Mars?**
   Run `distance-range`. Read the minimum, maximum, and current distance in AU.

4. **How round is Venus's orbit compared with Mars's?**
   Run `venus-orbit`. A smaller eccentricity means an orbit closer to a circle.

5. **How does Mercury's orbital size and shape compare with Venus's?**
   Run `mercury-orbit`. Compare semiMajorAxisAu and eccentricity in the elements block.

Edit the inputs and output fields in [scenarios.json](./scenarios.json) to make a scenario your own. A trailing `Z` in a timestamp means UTC.

## 📊 Read a result

**What numbers do I need to draw a simple Mars orbit diagram?**

Read elements for the size, shape, and tilt of the orbit. Here is a shortened result from the live API. Decimals are rounded for readability.

```json
{
  "object": "Mars",
  "elements": {
    "semiMajorAxisAu": 1.52367551,
    "eccentricity": 0.0933134,
    "inclinationDegrees": 1.8498883
  }
}
```

<details>
<summary>See the inputs for this request</summary>

The SDK calls `EphemerisOrbit` with these inputs.

```json
{
  "time": "2000-01-01T12:00:00Z",
  "objectName": "Mars",
  "operation": "Elements",
  "center": "Auto",
  "method": "Mean"
}
```

</details>

## 🧰 More SDKs

<details>
<summary>Java</summary>

Use JDK 21 and Git. Set `JAVA_HOME` to your JDK. On Windows, enter `.sdk-java`, run `.\mvnw.cmd -DskipTests package`, then return to the example directory for the `java` command.

```sh
git clone https://github.com/VedAstro/VedAstro.Java.git .sdk-java
git -C .sdk-java checkout --detach ecc37ecdf4f4ecfe9f05a39e83f929fea062ca5d
(cd .sdk-java && ./mvnw -DskipTests package)
java --class-path .sdk-java/target/vedastro-1.0.0.jar Run.java draw-the-orbit
```

</details>

<details>
<summary>Go</summary>

Use Go 1.26 or later.

```sh
go mod download
go run . draw-the-orbit
```

</details>

<details>
<summary>Dart</summary>

Use Dart 3 and Git.

```sh
dart pub get
dart run run.dart draw-the-orbit
```

</details>

<details>
<summary>PHP</summary>

Use PHP 8.1 or later with the OpenSSL extension enabled and Git.

```sh
git clone https://github.com/VedAstro/VedAstro.PHP.git .sdk-php
git -C .sdk-php checkout --detach 03a0ae047fdf0038aae6c9b1385970cabccc7ee1
php run.php draw-the-orbit
```

</details>

If you hit the free-tier limit while trying several examples, wait a minute and run the next one.

[Browse all Ephemeris repos from the Python index](https://github.com/VedAstro/VedAstro.Ephemeris.Python) · [Node.js index](https://github.com/VedAstro/VedAstro.Ephemeris.NodeJS) · [MIT license](./LICENSE)

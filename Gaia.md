# Introduction to Gaia

## Overview

**Gaia** is a space telescope operated by the **European Space Agency (ESA)**. Its main goal is to create the **most detailed 3D map of our Milky Way galaxy ever made**.

Since its launch in **2013**, Gaia has measured the positions, distances, motions, and properties of **more than a billion stars**. The data it collects helps scientists understand how our galaxy formed, how it is changing, and how stars move through space.

### Why Is Gaia Important?

Before Gaia, astronomers only had accurate distances for a relatively small number of nearby stars. Gaia changed this by measuring:

* **Where stars are** in the sky
* **How far away they are**
* **How fast they are moving**
* **How bright and what colour they are**

With this information, Gaia allows astronomers to build a **three-dimensional map of the Milky Way**, rather than just a flat picture.

## Main Objectives of Gaia

Gaia was designed with several key scientific objectives:

### 1. Map the Milky Way in 3D

By measuring **stellar parallax**, Gaia determines distances to stars across much of the galaxy, allowing scientists to map its structure, including:

* Spiral arms
* The galactic disk
* The central bulge

### 2. Measure Stellar Motion

Gaia tracks how stars move across the sky over time. This motion helps astronomers:

* Trace the **history of the Milky Way**
* Identify **star clusters and stellar streams**
* Study how gravity affects stars

### 3. Study Stellar Properties

Using brightness and colour data, Gaia estimates physical properties such as:

* Surface temperature
* Size and mass (indirectly)
* Age (using models)

This helps scientists understand **how stars are born, live, and die**.

### 4. Discover Special Objects

Gaia also detects and studies:

* **Variable stars** (stars that change brightness)
* **Binary and multiple star systems**
* **Exoplanet candidates** (through star motion)
* **Asteroids and other Solar System objects**

## How Gaia Works (Simple Explanation)

Gaia slowly rotates in space and continuously scans the sky. Instead of pointing at one object at a time, it:

* Sweeps the entire sky repeatedly
* Measures tiny changes in star positions
* Combines observations taken over many years

By comparing these measurements, Gaia can detect extremely small movements — sometimes smaller than the width of a human hair seen from thousands of kilometres away.

## Where Is Gaia Located?

Gaia orbits around the **L2 (Lagrange Point 2)**, about **1.5 million kilometres from Earth**, in the direction away from the Sun.

This location allows Gaia to:

* Have a stable temperature
* Avoid Earth’s shadow
* Observe the sky without interference from Earth

## Gaia Data Releases

Gaia releases its data in stages, called **Data Releases (DR)**:

* **DR1** – First basic measurements
* **DR2** – Major improvement in accuracy and quantity
* **EDR3 / DR3** – Current major release with:

  * Improved distances and motions
  * Star properties (temperature, brightness, colour)
  * Radial velocities and variability information

Each new release improves accuracy and adds new types of data.

## Who Uses Gaia Data?

Gaia data is used by:

* Professional astronomers
* University researchers
* Teachers and students
* Citizen science projects

The data is **publicly available**, meaning anyone can explore real space data.# Gaia DR3 Data

# Gaia Data Release 3 (DR3)

## Accessing data
Download the CSV files within the Gaia folder to access a small sample of the Gaia Data. For the full dataset, please see [this link](https://gea.esac.esa.int/archive/). Below are a list of parameters that are provided for each star in the dataset, along with what they mean.

## 1. Identifying a Star

| Column      | What it means                                                           |
| ----------- | ----------------------------------------------------------------------- |
| `source_id` | A unique ID number for each star (like a barcode)                       |
| `ref_epoch` | The year when the position measurements are referenced (usually 2016.0) |

## 2. Position of the Star in the Sky

These columns tell us **where the star is located** on the sky.

| Column      | Units   | Explanation                                     |
| ----------- | ------- | ----------------------------------------------- |
| `ra`        | degrees | Right Ascension – similar to longitude on Earth |
| `dec`       | degrees | Declination – similar to latitude on Earth      |
| `ra_error`  | mas     | Uncertainty in Right Ascension                  |
| `dec_error` | mas     | Uncertainty in Declination                      |

*(mas = milliarcseconds, 1/3600000 of a degree)*

## 3. Distance to the Star (Parallax)

Gaia measures distance using **parallax**, which is the apparent shift of a star due to Earth’s motion around the Sun.

| Column           | Units | Explanation             |
| ---------------- | ----- | ----------------------- |
| `parallax`       | mas   | Measured parallax angle |
| `parallax_error` | mas   | Uncertainty in parallax |

**Important notes for students:**

* A **larger parallax** means the star is **closer**.
* Parallax values can sometimes be **negative** due to measurement uncertainty.

## 4. Motion of the Star (Proper Motion)

These columns describe how fast the star moves **across the sky**.

| Column        | Units  | Explanation                        |
| ------------- | ------ | ---------------------------------- |
| `pmra`        | mas/yr | Motion in Right Ascension per year |
| `pmdec`       | mas/yr | Motion in Declination per year     |
| `pmra_error`  | mas/yr | Error in RA motion                 |
| `pmdec_error` | mas/yr | Error in Dec motion                |

## 5. Brightness of the Star (Photometry)

Gaia measures brightness in three colours:

* **G** (Gaia's observing band)
* **BP** (blue light)
* **RP** (red light)

| Column             | Units | Explanation                     |
| ------------------ | ----- | ------------------------------- |
| `phot_g_mean_mag`  | mag   | Brightness in G band            |
| `phot_bp_mean_mag` | mag   | Brightness in blue light        |
| `phot_rp_mean_mag` | mag   | Brightness in red light         |
| `bp_rp`            | mag   | Colour of the star (blue − red) |

**Key idea:**

* Smaller magnitude = **brighter star**
* `bp_rp` tells us about **temperature** (blue = hotter, red = cooler)

## 7. Speed Towards or Away from Earth (If Available)

Some stars have their **radial velocity** measured.

| Column                  | Units | Explanation                      |
| ----------------------- | ----- | -------------------------------- |
| `radial_velocity`       | km/s  | Speed towards or away from Earth |
| `radial_velocity_error` | km/s  | Uncertainty in speed             |

## 8. Physical Properties of the Star (Some Stars Only)

These values are estimated using models.

| Column             | Units | Explanation                       |
| ------------------ | ----- | --------------------------------- |
| `teff_gspphot`     | K     | Surface temperature               |
| `logg_gspphot`     | dex   | Surface gravity                   |
| `mh_gspphot`       | dex   | Metal content compared to the Sun |
| `distance_gspphot` | pc    | Estimated distance                |

## 9. Is the Star Variable?

| Column               | Explanation                     |
| -------------------- | ------------------------------- |
| `phot_variable_flag` | Indicates if brightness changes |
| `best_class_name`    | Type of variable star           |

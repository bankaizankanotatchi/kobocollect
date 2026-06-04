# j'ai crée une nouvelle source
git remote add originJustin https://github.com/bankaizankanotatchi/kobocollect.git
git push -u originJustin main
# Les variantes  pour lancer le projet kobo :

CommandeCe que ça fait
./gradlew assembleDebug Compile → génère juste l'APK (dans build/outputs/apk/)
./gradlew installDebug Compile → génère l'APK → l'installe sur le device
./gradlew assembleRelease Compile en mode release (optimisé, signé)


./gradlew installDebug        # compiler + installer sur le device
./gradlew assembleDebug       # compiler seulement (génère l'APK)
./gradlew clean               # nettoyer le build
./gradlew tasks               # voir toutes les tâches disponibles

# KoboCollect — Modifications & Solutions

> Projet : https://github.com/kobotoolbox/collect
> Date : Mai 2026

---

## 1. SDK Android non trouvé

**Problème :** `SDK location not found` au premier build.

**Fichier :** `collect/local.properties`

**Solution :**

```bash
echo "sdk.dir=/home/kes-dev-server/Android/Sdk" > ~/Téléchargements/collect/local.properties
```

---

## 2. Fond de carte satellite ESRI par défaut

### 2.1 Ajouter la source ESRI

**Fichier :**

```
collect_app/src/main/java/org/odk/collect/android/geo/MapConfiguratorProvider.java
```

**Avant :**

```java
private static final String USGS_ATTRIBUTION = "Map services...";

// Pas de source ESRI
sourceOptions.add(new SourceOption(BASEMAP_SOURCE_OSM, ...));
```

**Après :**

```java
private static final String ESRI_ATTRIBUTION = "Tiles © Esri — Source: Esri, USGS, NOAA";
private static final String USGS_ATTRIBUTION = "Map services...";

// Source ESRI ajoutée AVANT OSM
sourceOptions.add(new SourceOption("esri", org.odk.collect.strings.R.string.satellite,
        new OsmDroidMapConfigurator(
                new WebMapService(
                        "ESRI Satellite", 0, 19, 256, ESRI_ATTRIBUTION,
                        "https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}"
                )
        )
));
sourceOptions.add(new SourceOption(BASEMAP_SOURCE_OSM, ...));
```

---

### 2.2 Définir ESRI comme source par défaut

**Fichier :**

```
collect_app/src/main/java/org/odk/collect/android/preferences/Defaults.kt
```

**Avant :**

```kotlin
hashMap[ProjectKeys.KEY_BASEMAP_SOURCE] = ProjectKeys.BASEMAP_SOURCE_GOOGLE
```

**Après :**

```kotlin
hashMap[ProjectKeys.KEY_BASEMAP_SOURCE] = "esri"
```

---

## 3. Drag and drop du marqueur GPS

### 3.1 Forcer le drag and drop pour toutes les questions GPS

**Fichier :**

```
collect_app/src/main/java/org/odk/collect/android/widgets/utilities/ActivityGeoDataRequester.kt
```

**Avant :**

```kotlin
it.putBoolean(EXTRA_DRAGGABLE_ONLY, hasPlacementMapAppearance(prompt))
```

**Après :**

```kotlin
it.putBoolean(EXTRA_DRAGGABLE_ONLY, true)
```

---

### 3.2 Ouvrir la carte (GeoPointMapActivity) pour toutes les questions GPS

**Fichier :**

```
collect_app/src/main/java/org/odk/collect/android/widgets/utilities/ActivityGeoDataRequester.kt
```

**Avant :**

```kotlin
if (isMapsAppearance(prompt)) GeoPointMapActivity::class.java else GeoPointActivity::class.java
```

**Après :**

```kotlin
GeoPointMapActivity::class.java
```

---

### 3.3 Lever le verrou du marqueur (isPointLocked)

**Fichier :**

```
geo/src/main/java/org/odk/collect/geo/geopoint/GeoPointMapActivity.java
```

**Avant :**

```java
// Ligne ~273
isPointLocked = true;
placeMarker(point);
```

**Après :**

```java
isPointLocked = false;
placeMarker(point);
```

---

### 3.4 Permettre le drag même sans intentDraggable (onLongPress)

**Fichier :**

```
geo/src/main/java/org/odk/collect/geo/geopoint/GeoPointMapActivity.java
```

**Avant :**

```java
public void onLongPress(MapPoint point) {
    if (intentDraggable && !intentReadOnly && !isPointLocked) {
        placeMarker(point);
        enableZoomButton(true);
        isDragged = true;
    }
}
```

**Après :**

```java
public void onLongPress(MapPoint point) {
    if (!intentReadOnly) {
        placeMarker(point);
        enableZoomButton(true);
        isDragged = true;
    }
}
```

---

### 3.5 Rendre le marqueur draggable dans OSMDroid

**Fichier :**

```
osmdroid/src/main/java/org/odk/collect/osmdroid/OsmDroidMapFragment.java
```

**Avant :**

```java
marker.setDraggable(markerDescription.isDraggable());
```

**Après :**

```java
marker.setDraggable(true);
```

---

### 3.6 Sauvegarder la position du marqueur après drag

**Fichier :**

```
geo/src/main/java/org/odk/collect/geo/geopoint/GeoPointMapActivity.java
```

**Avant :**

```java
public void returnLocation() {
    String result = null;
    if (setClear || (intentReadOnly && featureId == -1)) {
        result = "";
    } else if (isDragged || intentReadOnly || pointFromIntent) {
        result = formatResult(map.getMarkerPoint(featureId));
    } else if (location != null) {
        result = formatResult(location);
    }
}
```

**Après :**

```java
public void returnLocation() {
    String result = null;
    if (setClear || (intentReadOnly && featureId == -1)) {
        result = "";
    } else if (featureId != -1) {  // ← sauvegarde toujours si un marqueur existe
        result = formatResult(map.getMarkerPoint(featureId));
    } else if (location != null) {
        result = formatResult(location);
    }
}
```

---

### 3.7 Rendre le marqueur draggable dans GeoPointMapActivity

**Fichier :**

```
geo/src/main/java/org/odk/collect/geo/geopoint/GeoPointMapActivity.java
```

**Avant :**

```java
private void placeMarker(@NonNull MapPoint point) {
    map.clearFeatures();
    featureId = map.addMarker(new MarkerDescription(point,
        intentDraggable && !intentReadOnly && !isPointLocked,
        MapFragment.CENTER,
        new MarkerIconDescription(org.odk.collect.icons.R.drawable.ic_map_point)));
}
```

**Après :**

```java
private void placeMarker(@NonNull MapPoint point) {
    map.clearFeatures();
    featureId = map.addMarker(new MarkerDescription(point,
        !intentReadOnly,  // ← drag activé sauf en mode lecture seule
        MapFragment.CENTER,
        new MarkerIconDescription(org.odk.collect.icons.R.drawable.ic_map_point)));
}
```

---

## 4. Résumé des fichiers modifiés

| Fichier                        | Modification                                                  |
| ------------------------------ | ------------------------------------------------------------- |
| `local.properties`             | Chemin SDK Android                                            |
| `MapConfiguratorProvider.java` | Source ESRI satellite ajoutée                                 |
| `Defaults.kt`                  | ESRI défini comme fond de carte par défaut                    |
| `ActivityGeoDataRequester.kt`  | Drag forcé + GeoPointMapActivity pour tous                    |
| `GeoPointMapActivity.java`     | isPointLocked=false, onLongPress, returnLocation, placeMarker |
| `OsmDroidMapFragment.java`     | setDraggable(true) forcé                                      |

---

## 5. Commande de build

```bash
cd ~/Téléchargements/collect
./gradlew installDebug
```

---

## 6. Leçons apprises

- **KoboCollect** est un fork d'**ODK Collect** — les deux partagent le même code de base
- Le projet est **multi-modules** : `maps/`, `osmdroid/`, `google-maps/`, `geo/`, `collect_app/`
- **OSMDroid** supporte le drag via `marker.setDraggable(true)` + `OnMarkerDragListener`
- Le drag est contrôlé par **3 verrous** : `intentDraggable`, `intentReadOnly`, `isPointLocked`
- La carte de saisie GPS = **GeoPointMapActivity** (avec bouton Accepter)
- La carte de visualisation = **FormMapActivity** (sans bouton Accepter, pas modifiable)
- Pour éditer un formulaire finalisé → il faut lever le verrou de finalisation séparément
- L'apparence XLSForm `placement-map` active nativement le drag sans modification de code

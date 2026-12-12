# Chapter 229 - Model Places with Spatial Data

| [Previous: Chapter 228 - Search Articles with Full-Text Indexes](./228-search-articles-with-full-text-indexes.md) | [Next: Chapter 230 - Schedule Recurring Tasks with Events](./230-schedule-recurring-tasks-with-events.md) |

**Course section:** Database design and operations
**Prerequisites:** Data types, indexes, and basic geometry
**Core idea:** Spatial types store geometric objects such as points and areas. Spatial functions can test relationships and calculate properties; spatial indexes help filter geometric candidates.

## Spatial data is more than two numbers

You could store a location in two numeric columns, but a spatial type also records that the values form a geometric object in a coordinate reference system. This makes spatial functions and geometry-aware indexes possible.

Common geometry types include:

- `POINT` for one location;
- `LINESTRING` for an ordered path;
- `POLYGON` for a closed area;
- multi-geometries for collections of related shapes.

## Understand SRIDs and coordinates

An SRID identifies the spatial reference system used by a geometry. SRID 0 is Cartesian coordinates with application-defined units. SRID 4326 is a geographic coordinate system commonly associated with longitude and latitude on Earth.

Coordinates without a clear reference system are easy to misuse. A value of `(5, 10)` could mean grid units, meters in a local projection, or longitude and latitude depending on its SRID and convention.

When working with longitude/latitude, axis order matters. The examples below explicitly request `axis-order=long-lat` so the first coordinate is longitude and the second is latitude.

## Create a spatial column and index

Spatial indexes require a spatial column with a declared SRID and NOT NULL in supported configurations.

~~~sql
CREATE TABLE service_places (
  place_id INT PRIMARY KEY,
  place_name VARCHAR(100) NOT NULL,
  location POINT NOT NULL SRID 4326,
  SPATIAL INDEX idx_service_location (location)
) ENGINE=InnoDB;
~~~

The SRID restriction ensures that values stored in the column use the same spatial reference system.

## Insert points with WKT

WKT (Well-Known Text) is a readable geometry representation. This example stores Bengaluru-like longitude and latitude values.

~~~sql
INSERT INTO service_places (place_id, place_name, location)
VALUES (
  1,
  'Central Desk',
  ST_GeomFromText('POINT(77.5946 12.9716)', 4326, 'axis-order=long-lat')
);
~~~

Add another point:

~~~sql
INSERT INTO service_places (place_id, place_name, location)
VALUES (
  2,
  'North Desk',
  ST_GeomFromText('POINT(77.6080 13.0358)', 4326, 'axis-order=long-lat')
);
~~~

Use ST_AsText to display a geometry as WKT:

~~~sql
SELECT place_name, ST_AsText(location) AS location_wkt, ST_SRID(location) AS srid
FROM service_places;
~~~

## Calculate point distance

ST_Distance_Sphere returns a spherical distance in meters for supported point geometries.

~~~sql
SELECT
  place_name,
  ST_Distance_Sphere(
    location,
    ST_GeomFromText('POINT(77.5946 12.9716)', 4326, 'axis-order=long-lat')
  ) AS distance_meters
FROM service_places
ORDER BY distance_meters;
~~~

This uses a spherical approximation. For precision-critical geographic work, choose an appropriate spatial reference system and method for the accuracy required.

## Create and inspect other shapes

~~~sql
SELECT ST_GeomFromText('LINESTRING(0 0, 4 2, 8 0)', 0) AS path;
SELECT ST_GeomFromText('POLYGON((0 0, 0 5, 5 5, 5 0, 0 0))', 0) AS boundary;
~~~

A polygon's final coordinate must close the ring by matching its first coordinate. The example uses a simple Cartesian square in SRID 0.

## Test spatial relationships

For Cartesian examples, use geometries with the same SRID:

~~~sql
SET @region = ST_GeomFromText(
  'POLYGON((0 0, 0 10, 10 10, 10 0, 0 0))', 0
);
SET @point_inside = ST_GeomFromText('POINT(4 5)', 0);
SET @point_outside = ST_GeomFromText('POINT(14 5)', 0);

SELECT ST_Contains(@region, @point_inside) AS inside_region;
SELECT ST_Contains(@region, @point_outside) AS outside_region;
~~~

ST_Contains checks whether the first geometry contains the second. Other useful predicates include ST_Within, ST_Intersects, and ST_Touches. Function names and boundaries matter: a point exactly on a polygon boundary is not considered contained by ST_Contains.

## Use a spatial index for candidate filtering

~~~sql
EXPLAIN
SELECT place_id, place_name
FROM service_places
WHERE MBRContains(
  ST_GeomFromText(
    'POLYGON((77.50 12.90, 77.50 13.10, 77.70 13.10, 77.70 12.90, 77.50 12.90))',
    4326,
    'axis-order=long-lat'
  ),
  location
);
~~~

MBR means minimum bounding rectangle. Rectangle-based predicates can provide an indexed candidate filter. A bounding rectangle may include locations outside an irregular shape, so use an exact geometry predicate as a follow-up check when the application requires exact containment. Verify the plan with EXPLAIN.

## Spatial function safety checks

- Both geometries in a multi-geometry operation generally need compatible SRIDs.
- Coordinates must fit the chosen reference system's valid ranges.
- Invalid WKT or malformed polygon rings can cause errors.
- A spatial index does not make every spatial function faster; inspect the plan.
- Distance units depend on the function and spatial reference system.
- Do not compare coordinates from different systems as if they shared units.

## Worked example: locations inside a local service area

This local Cartesian example finds points within a simple area. Its coordinates are generic grid units, not latitude and longitude.

~~~sql
CREATE TABLE grid_places (
  place_id INT PRIMARY KEY,
  label VARCHAR(80) NOT NULL,
  position POINT NOT NULL SRID 0,
  SPATIAL INDEX idx_grid_position (position)
) ENGINE=InnoDB;

INSERT INTO grid_places VALUES
  (1, 'Depot A', ST_GeomFromText('POINT(3 4)', 0)),
  (2, 'Depot B', ST_GeomFromText('POINT(15 4)', 0));

SET @service_area = ST_GeomFromText(
  'POLYGON((0 0, 0 10, 10 10, 10 0, 0 0))', 0
);

SELECT place_id, label
FROM grid_places
WHERE ST_Contains(@service_area, position);
~~~

## Quick questions with answers

1. **What does an SRID identify?**
   The spatial reference system and interpretation associated with a geometry.

2. **Which type stores one location?**
   POINT.

3. **Why must longitude/latitude axis order be clear?**
   Reversing the values can place a point in a completely different location or outside valid coordinate ranges.

4. **What does ST_Distance_Sphere return?**
   A spherical distance in meters for supported point geometries.

5. **Why might a bounding-box match need an exact predicate afterward?**
   A rectangle around a complex geometry can include points that are outside the actual shape.

## Exercises with solutions

### Exercise 1: create a path

Create a Cartesian line from `(1, 1)` to `(4, 7)` and display it as WKT.

**Solution:**

~~~sql
SELECT ST_AsText(
  ST_GeomFromText('LINESTRING(1 1, 4 7)', 0)
) AS route;
~~~

### Exercise 2: test point containment

Use a square from 0 to 8 on both axes and test whether `(3, 6)` is inside.

**Solution:**

~~~sql
SELECT ST_Contains(
  ST_GeomFromText('POLYGON((0 0, 0 8, 8 8, 8 0, 0 0))', 0),
  ST_GeomFromText('POINT(3 6)', 0)
) AS is_inside;
~~~

The result is 1 (true).

### Exercise 3: explain why SRIDs must match

Why can a distance operation reject two otherwise valid points?

**Solution:** The geometries may use different SRIDs, so their coordinates have incompatible spatial interpretations.

## Coding challenge: nearest service place

Store two SRID 4326 locations and return the place nearest to a supplied longitude/latitude point. Order by spherical distance and limit the result to one row.

**Solved solution:**

~~~sql
SELECT
  place_id,
  place_name,
  ST_Distance_Sphere(
    location,
    ST_GeomFromText('POINT(77.5946 12.9716)', 4326, 'axis-order=long-lat')
  ) AS distance_m
FROM service_places
ORDER BY distance_m
LIMIT 1;
~~~

## Key takeaways

- Spatial types store points, paths, areas, and other geometric values.
- SRIDs define how coordinates should be interpreted; keep them consistent.
- Spatial indexes require appropriate column definitions and help with candidate filtering.
- Choose exact predicates and distance functions that match the coordinate system and accuracy needs.

| [Previous: Chapter 228 - Search Articles with Full-Text Indexes](./228-search-articles-with-full-text-indexes.md) | [Next: Chapter 230 - Schedule Recurring Tasks with Events](./230-schedule-recurring-tasks-with-events.md) |
## References

- [Spatial data types](https://dev.mysql.com/doc/refman/8.4/en/spatial-types.html)

# Exact geometry and display artifacts

Input coordinates are bounded integers. Remove adjacent/repeated closing vertices, normalise outer CCW/hole CW and reject invalid ring topology. Within one operand rings/components cannot touch; across operands crossings/touches/coincident edges are supported.

Canonical coordinates use reduced (numerator,positive denominator) decimal strings; zero is 0/1. Orient/test/sort exactly with Python integers/Fraction, with a 4,096-bit growth cap. Arrangement fragments keep exact source/direction ownership and consistent half-edge twins/next/face cycles.

Regularised Boolean output contains only area components. Canonicalise winding, least exact vertex rotation and component order. Triangles have positive orientation, lie inside the selected region, have disjoint interiors and match its boundary/area. Independent coverage checks cannot be replaced by area equality alone.

SVG coordinates are labelled decimal display approximations. Selection publishes exact geometry plus verified derived exports; corrupted/interrupted output never replaces the previous complete artifact.

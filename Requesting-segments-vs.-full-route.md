*See also [#68 Allow straight lines (comment)](https://github.com/nrenner/brouter-web/issues/68#issuecomment-557214645)*

Differences between assembling a route with multiple requests for each segment between two waypoints and requesting the whole route at once with all waypoints:

- different route in case of "island-supression" because "waypoint matching" is re-used for single request ([brouter#264](https://github.com/abrensch/brouter/issues/264)), or error ([#465](https://github.com/nrenner/brouter-web/issues/465))
- no height when via point is on bridge/tunnel ([brouter#70](https://github.com/abrensch/brouter/issues/70))
- no continuous elevation buffer, cost can differ for exact same route with different via position
- turn instruction when via point is exactly on junction node? ([#356](https://github.com/nrenner/brouter-web/issues/356), [brouter#282](https://github.com/abrensch/brouter/issues/282))
- (initially, start and end point of adjoining segments were not guaranteed to match when requested individually)

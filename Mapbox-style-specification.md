# Duplicating project styles

The following links will clone the project's styles into your Mapbox Studio account:

- [transit-a11y-light](https://api.mapbox.com/styles/v1/ivyrze/cl5k1uym5001b14owm2hseorf.html?title=copy&access_token=pk.eyJ1IjoiaXZ5cnplIiwiYSI6ImNremx0dDI1eDU5Zmwyb25rbXpwaGVyMXcifQ.cvHtPNLuY5NSA_dqcjKzrA&zoomwheel=true&fresh=true)
- [transit-a11y-dark](https://api.mapbox.com/styles/v1/ivyrze/cl68awgny000d15pb0bky3nj1.html?title=copy&access_token=pk.eyJ1IjoiaXZ5cnplIiwiYSI6ImNremx0dDI1eDU5Zmwyb25rbXpwaGVyMXcifQ.cvHtPNLuY5NSA_dqcjKzrA&zoomwheel=true&fresh=true)

# Creating a new style from scratch

If you decide to create your own style, you'll need to follow the spec:

Layer name | Description | Implementation
---|---|---
`stops-label` | Labelled icon that shows when zoomed in | Can utilize the `wheelchair_boarding` attribute to show an appropriate icon
`stops-label-warning` | Used to show a third icon based on real-time outages | Initially needs a filter applied to show none of the features
`stops-icon` | Dot to represent each stop when zoomed out | Usage is optional

The seeder will provide the `transit-a11y-stops` and `transit-a11y-routes` datasets to be used in your styles.
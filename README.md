# San Antonio Zoo live map

**[Open the map](https://mosni.github.io/zoo-live-map/)**

I was at the San Antonio Zoo and wanted to see what a one-shot prompt could do. So I asked Claude to find the zoo map, make it interactive, line it up with real coordinates and show my location on it.

![The map with a walking route from the Beastro Restaurant to the gorillas](screenshot.jpg)

It wasn't purely one shot. The zoo's website blocked automated downloads, so I supplied the map picture myself, and a couple of follow-ups got it hosted here so the location prompt would work.

## What it does

- Shows your live location on the zoo's own illustrated map
- Search or filter 98 places: animals, food, restrooms, shops, activities and Zoo Lights spots
- Sorts places by distance once it knows where you are
- Draws a walking route from you, or from the entrance

Your location stays in your browser. The page doesn't send it anywhere.

## How the alignment works

An illustrated map isn't to scale, so GPS coordinates can't be placed on it directly. The page matches 25 landmarks on the drawing, such as the Bird House, the carousel and the lake, to their OpenStreetMap coordinates. It then bends everything in between to fit, using a thin-plate spline.

In a leave-one-out check, landmarks were typically within about 20 ft, and up to about 60 ft off near the edges. The parking garage is less certain. Phone GPS error comes on top of that.

## Good to know

- This is the Zoo Lights edition of the map, so the event spots will go out of date.
- Many animal names were read from the silhouettes on the map, so a few may be wrong.
- Routes are approximate. Follow the signs and paths at the zoo.

## Run it yourself

There's no build step: `index.html` is the page and `map.webp` is the picture. Browsers only share location with secure pages, so use `https` or `localhost`:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Credits

Unofficial, and not affiliated with San Antonio Zoo. The map artwork belongs to San Antonio Zoo. Landmark and walkway data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright).

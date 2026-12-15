# Images

Every photo on the website, where it is used, where it came from and the size to aim for
when you replace it.

The **Photo credits** page on the website is built from the first table below, so keep
its columns in the same order. To swap a photo, see "Changing a photo" in README.md.

## Photos on the site

| File (in public/images/) | Used on | Source | Photographer / owner | Licence | Recommended size |
| --- | --- | --- | --- | --- | --- |
| thorpe-log-yard | Home: hero banner; social sharing image | Our own photo of the Ngome log yard (original: my-photos/thorpe-log-yard.jpg) | Thorpe Timbers | Our own photo | 1920 × 1080 (landscape, at least 1600 wide) |
| thorpe-wood-mizer-sawmill | Home: intro section; About: family story | Our own photo of the Wood-Mizer sawmill (original: my-photos/thorpe-wood-mizer-sawmill.jpg) | Thorpe Timbers | Our own photo | 1200 × 900 (4:3) |
| thorpe-treatment-plant | About: Thorpe Timbers today | Our own photo of the pole treatment plant (original: my-photos/thorpe-treatment-plant.jpg) | Thorpe Timbers | Our own photo | 1600 × 1000 (16:10) |
| sunlit-pine-timber | Products: top banner | AI-generated image supplied by Thorpe Timbers (original: my-photos/sunlit-pine-timber.jpg) | Thorpe Timbers | AI-generated (see note 1) | 1920 × 800 (wide landscape) |
| rough-sawn-pine-stacks | About: top banner; Products and Home: Structural Timber card | AI-generated image supplied by Thorpe Timbers (original: my-photos/rough-sawn-pine-stacks.jpg) | Thorpe Timbers | AI-generated (see note 1) | 1200 × 800 (3:2) |
| poles-entering-treatment-cylinder | Products and Home: CCA Treated Poles card | AI-generated image supplied by Thorpe Timbers (original: my-photos/poles-entering-treatment-cylinder.jpg) | Thorpe Timbers | AI-generated (see note 1) | 1200 × 800 (3:2) |
| sawn-boards-close-up | Products and Home: Furniture Grade Timber card | Stock photo, Adobe Stock preview (original: my-photos/sawn-boards-close-up.jpg) | Unknown | Not licensed: preview only (see note 2) | 1200 × 800 (3:2) |

### Notes

1. **AI-generated images.** These three were supplied as finished images and look
   AI-generated. They show a generic sawmill, not our own, so swap them for photos of
   our own timber and poles when we have them. The CCA card shows untreated poles going
   into the cylinder.
2. **Preview only: replace before going live.** The close-up of sawn boards has an Adobe
   Stock file name ("360_F_…") and is a small 540-pixel preview. It needs a paid licence
   for business use, or a replacement with our own photo, before the site goes live.
3. Our own iPhone photos were converted from HEIC to JPEG, turned the right way up and
   stripped of location data before being added. The full-size originals are kept in the
   project files, not in this repository. A second photo of the treatment cylinder
   (IMG_2675, upright) is also there and not used, as it shows the same thing.

## Suggested free replacements

### Products with no photo yet

These products currently show a "Photo coming soon" panel. Best option: a photo of our
own product at the mill (1200 × 800, landscape). Stock photos could not be downloaded
from the build environment, so the links below are **suggestions only**. They were
found by search and have not been viewed, so check each one looks right (South African
plantation timber, no snow, no logos, no posed people) before using it.

| Product (image slot) | Suggested stock photo | Site | Photographer |
| --- | --- | --- | --- |
| Pallet Material | Choose from https://www.pexels.com/search/wooden%20pallets/ (a stack of new, unbranded pallet boards or pallets) | Pexels | Shown on the photo page |
| Decking | https://unsplash.com/photos/a-wooden-deck-surrounded-by-trees-and-plants-h4r2V9fdf5Q | Unsplash | Shown on the photo page |
| Firewood | https://www.pexels.com/photo/brown-fire-wood-170560/ or https://www.pexels.com/photo/pile-of-firewoods-235964/ | Pexels | Shown on the photo page |
| Sawdust & Shavings | https://unsplash.com/photos/selective-photography-sawdust-on-plank-hdW4rZPHe2g, or choose from https://unsplash.com/s/photos/wood-shavings | Unsplash | Clem Onojeghuo (first link) |

### Replacing the stock photos above

Search these and pick South African-looking plantation scenes (pine/gum, no snow, no
logos, no posed people), landscape, 1920 pixels wide or more:

- Log yard / hero: https://unsplash.com/s/photos/log-yard and https://www.pexels.com/search/sawmill/
- Sawmill machinery: https://unsplash.com/s/photos/sawmill
- Stacked sawn timber: https://www.pexels.com/search/lumber/
- Pine plantation: https://unsplash.com/s/photos/pine-plantation
- Timber truck: https://www.pexels.com/search/logging%20truck/

Download each one, put it in `my-photos/`, point the matching entry in
`src/data/images.json` at it, and update its row in the first table.

Both Unsplash and Pexels allow free commercial use without attribution, but we credit
photographers on the Photo credits page anyway. When you add one of these, move its row
into the first table with the photographer's name and the photo page link.

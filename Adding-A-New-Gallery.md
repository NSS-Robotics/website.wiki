# Adding A New Gallery

Adding a new gallery takes a couple of steps since there's a couple files which need to be created but I've tried to set things up to make it as painless as possible

## Create A New Gallery Page File

Create a new astro file in the [/pages/albums/whatever-year-it-is/](https://github.com/NSS-Robotics/website/tree/staging/src/pages/albums) directory with the name of what you want the new gallery to be called. Ex. `buildseason.astro`. This is the file which is going to contain all the info like paths to images so the site knows where to get the images from.

The file should should look like this:
```astro
---
import GalleryLayout from '../../../layouts/GalleryLayout.astro';
import GalleryImages from '../../../components/Gallery/GalleryImages.astro';
import MainLayout from '../../../layouts/MainLayout.astro';
import ImageHeader from '../../../components/ImageHeader.astro';
import GalleryImagesFlopped from '../../../components/Gallery/GalleryImagesFlopped.astro';
---

<MainLayout title="Knight Owls - <gallery-name-goes-here (This is the title that's going to show up in the tab)>">
  <ImageHeader
    title="<gallery-name-goes-here (This is the big text over the header image)>"
    background="<gallery-header-path-goes-here>"
  />
  <GalleryLayout>
    <GalleryImages
      images={['<image-paths-go-here>', '<image-paths-go-here>']}
    />
    <GalleryImagesFlopped images={['<images-which-need-rotating-paths-go-here>', '<images-which-need-rotating-paths-go-here>']} />
  </GalleryLayout>
</MainLayout>
```

## Adding The Actual Images
### Quick notes
- All the images for the gallery get stored in the [/public/images/albums/whatever-year-it-is/folder-with-the-gallery-name](https://github.com/NSS-Robotics/website/tree/staging/public/images/albums).
- All the images are taken in as **.jpg**'s and when the site gets built and published they all get converted to **.webp**'s since they look the same but the files are way smaller in size.

All of the images being added should be named numerically. Let's say you have 5 images, your folder with all the images should look like
```
public/
├─ images/
│  ├─ albums/
│  │  ├─ whatever-year-it-is/
│  │  │  ├─ event-name/
│  │  │  │  ├─ 1.jpg
│  │  │  │  ├─ 2.jpg
│  │  │  │  ├─ 3.jpg
│  │  │  │  ├─ 4.jpg
│  │  │  │  ├─ 5.jpg
```

Once you have all your images added into the folder corresponding with the year and event and all your **jpg**'s are named numerically it's time to acctually get them added to the file so the site knows how to display them.

## Updating The Gallery File With Image Paths
Let's jump back over to the file we made in the [first step](https://github.com/NSS-Robotics/website/wiki/Adding-A-New-Gallery#create-a-new-gallery-page-file) with the gallery layout which currently looks like
```astro 
  <GalleryLayout>
    <GalleryImages
      images={['<image-paths-go-here>', '<image-paths-go-here>']}
    />
    <GalleryImagesFlopped images={['<images-which-need-rotating-paths-go-here>', '<images-which-need-rotating-paths-go-here>']} />
  </GalleryLayout>
```

We're going to update the bits labeled `<image-paths-go-here>` so the site knows where to look for the images it's going to display. Assuming that your folder structure looks like the example one in the [quick notes](https://github.com/NSS-Robotics/website/wiki/Adding-A-New-Gallery#quick-notes) you'd want to update your `<GalleryImages>` tags so they they'd look like this
```astro 
  <GalleryLayout>
    <GalleryImages
      images={['/public/images/albums/whatever-year-it-is/event-name/1.jpg', '/public/images/albums/whatever-year-it-is/event-name/2.jpg', ...]}
    />
    <GalleryImagesFlopped images={['<images-which-need-rotating-paths-go-here>', '<images-which-need-rotating-paths-go-here>']} />
  </GalleryLayout>
```

### Images Which Need Flopping
Depending on the way that the image was taken, it's not uncommon for them to be shown sideways by default which is what the `GalleryImagesFlopped>` component is for. It works the same way as the standard `<GalleryImages>` component except that it rotates the images by 90° so they appear upright when loaded into the gallery. 

For this example let's say that `4.jpg` and `5.jpg` need rotating while the rest of them decide to play nice and don't need rotating. Do do this you'd want your code to look like this
```astro 
  <GalleryLayout>
    <GalleryImages
      images={['/public/images/albums/whatever-year-it-is/event-name/1.jpg', '/public/images/albums/whatever-year-it-is/event-name/2.jpg', ...]}
    />
    <GalleryImagesFlopped images={['/public/images/albums/whatever-year-it-is/event-name/4.jpg', '/public/images/albums/whatever-year-it-is/event-name/5.jpg']} />
  </GalleryLayout>
```
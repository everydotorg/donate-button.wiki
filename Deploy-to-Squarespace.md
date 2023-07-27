## Requirements

To complete Step 2 for the full embed experience, you will need a paid Squarespace account that allows custom Javascript (Business tier or higher).

## Process

### Step 1: Set up a donate link on your site

1. Determine your donate URL. It will be in this format: `https://www.every.org/<your nonprofit slug>#/donate`.
   - For example, `https://www.every.org/maps#/donate` is the donation link for the `MAPS` nonprofit. If you visit that URL, it will open a page where you can support MAPS.
1. Log into Squarespace and go to the Dashboard.
1. Select your site
1. Go to `Pages`
1. Click on the page you want to add a donate button to.
1. Click on `Edit` on the left corner of the page
1. Add a button on your page.
   - Set the web address to the donate URL above.
1. Click on the `Done > Save` button to make the donate link live.

Now, if you click the button you created, it will take you to your nonprofit's Every.org profile, with the donate modal open.

The next step will be to make the button open donate flow without leaving your website.

### Step 2: Open the in-site donate flow instead of redirecting to Every.org

1. Go back to the Squarespace dashboard.
1. Select your site
1. Go to `Settings > Advanced > Code Injection`
1. Edit the following code snippet to `Head` textfield:

```html
<script async defer src="https://embeds.every.org/0.4/button.js"></script>
```


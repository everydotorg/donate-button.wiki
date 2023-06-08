## Process

### Step 1: Set up a donate link on your site

1. Determine your donate URL. It will be in this format: `https://www.every.org/<your nonprofit slug>#/donate`.
   - For example, `https://www.every.org/maps#/donate` is the donation link for the `MAPS` nonprofit. If you visit that URL, it will open a page where you can support MAPS.
1. Log into Weebly and go to the Dashboard.
1. Go to `Edit Site`
1. Go to `Pages`
1. Click on the page you want to add a donate button to.
1. Add a button on your page.
   - Click on the button and then select `Link > Website URL`
   - Set the web address to the donate URL above.
   - For the `Open in a new window` check, either selected or not are fine.
1. Click on the `Publish` button to make the donate link live.

Now, if you click the button you created, it will take you to your nonprofit's Every.org profile, with the donate modal open.

The next step will be to make the button open donate flow without leaving your website.

### Step 2: Open the in-site donate flow instead of redirecting to Every.org

1. Go back to the Weebly dashboard.
1. Go to `Edit Site`
1. Go to `Integrations`
1. Click `Add custom header code`
1. Add the following code snippet to textfield.
   ```html
     <script async defer src="https://embeds.every.org/0.4/button.js"></script>
    ```
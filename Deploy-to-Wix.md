## Requirements

You will need to have paid for a Premium Wix account, and connected a domain for this to work. Additionally, due to limitations on how Wix allows custom code to be run, it will only work on your domain, so you can't preview the `donate-button` without actually publishing it.

## Process

### Step 1: Set up a donate link on your site

1. Determine your donate URL. It will be in this format: `https://www.every.org/<your nonprofit slug>/donate`.
   - For example, `https://www.every.org/maps/donate` is the donation link for the `MAPS` nonprofit. If you visit that URL, it will open a page where you can support MAPS.
1. Log into Wix and go to the dashboard.
1. On the site you want to add a donate button to, click `Site Actions > Edit Page`.
1. Add a button on your page.
1. Click the link icon to make the button into a link.
1. Set the button to link to a `Web Address`.
   - Set the web address to the donate URL above.
   - For the `How does it open?` question, either `New Window` or `Current Window` are fine.
1. Click on the `Publish` button to make the donate link live.

Now, if you click the button you created, it will take you to your nonprofit's Every.org profile, with the donate modal open.

The next step will be to make the button open donate flow without leaving your website.

### Step 2: Open the in-site donate flow instead of redirecting to Every.org

1. Go back to the Wix dashboard.
1. In the left-hand, black sidebar, scroll down and click on `Settings`
1. Scroll down and click on `Custom Code`
1. Scroll down and click the `Body - End` `Add Code` link
1. Edit the following code snippet to contain your nonprofit slug, instead of `your-nonprofit-slug`:

**Version 0.2**
```js
    <script>
      (function () {
        document.addEventListener("DOMContentLoaded", function () {
          document
            .querySelector("#edoDonateButtonScript")
            .addEventListener("load", () => {
              var nonprofitSlug = "your-foundation";

              everyMonthWidget.setOptions({
                // options
              });

              activateEdoDonateButtons(nonprofitSlug);
            });
        });

        var tries = 0;
        function activateEdoDonateButtons(slug) {
          var selector = "a[href='https://www.every.org/" + slug + "/donate']";
          var btns = document.querySelectorAll(selector);
          if (btns.length === 0 && tries < 20) {
            tries++;
            setTimeout(() => activateEdoDonateButtons(slug), 250);
          }
          for (var i = 0; i < btns.length; ++i) {
            btns[i].addEventListener("click", (e) => {
              e.preventDefault();
              everyMonthWidget.show();
            });
          }
        }
      })();
    </script>
    <script
      async
      defer
      id="edoDonateButtonScript"
      src="https://assets.every.org/dist/donate-button/0.2/index.js"
    ></script>
```

**Version 0.3**
```js
    <script>
      (function () {
        document.addEventListener("DOMContentLoaded", function () {
          document
            .querySelector("#edoDonateButtonScript")
            .addEventListener("load", () => {
              var nonprofitSlug = "your-foundation";

              everyDotOrgDonateButton.setOptions({
                nonprofitSlug,
                // options
              });

              activateEdoDonateButtons(nonprofitSlug);
            });
        });

        var tries = 0;
        function activateEdoDonateButtons(slug) {
          var selector = "a[href='https://www.every.org/" + slug + "/donate']";
          var btns = document.querySelectorAll(selector);
          if (btns.length === 0 && tries < 20) {
            tries++;
            setTimeout(() => activateEdoDonateButtons(slug), 250);
          }
          for (var i = 0; i < btns.length; ++i) {
            btns[i].addEventListener("click", (e) => {
              e.preventDefault();
              everyDotOrgDonateButton.showWidget();
            });
          }
        }
      })();
    </script>
    <script
      async
      defer
      id="edoDonateButtonScript"
      src="https://assets.every.org/dist/donate-button/0.3/index.js"
    ></script>
```

Copy that code and paste it into the box on Wix that says `Paste the code snippet here:`, then click `Apply`

Your site now should be live with the donate button!
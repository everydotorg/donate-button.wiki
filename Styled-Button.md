# Styled Button

If you don't want to create a button in your site and style it, you can use our styled button that it's fully customizable. You only have to provide us a valid link.

![generic donate button](https://github.com/everydotorg/donate-button/blob/main/docs/assets/generic-button.png)

## Automatically convert buttons

On your site create `<a>` elements with a valid `href` to the nonprofit on every.org. You can add `/crypto` at the end if you want to link the users to the donation with cryptocurrencies

https://every.org/:slug/donate(/crypto)
Examples: 
`https://every.org/owid/donate`
`https://every.org/maps/donate/crypto`

Then you should add this script at the end of the body:

```js
    <script>
      (function () {
        document.addEventListener("DOMContentLoaded", function () {
          document
            .querySelector("#edoDonateButtonScript")
            .addEventListener("load", () => {
              everyDotOrgDonateButton.initButtons({
                // options
              });
            });
        });

      })();
    </script>
    <script
      async
      defer
      id="edoDonateButtonScript"
      src="https://assets.every.org/dist/donate-button/0.2/index.js"
    ></script>
```

## Configuration

### Minimum Configuration
You don't need to add any extra configuration besides the link by default. 
You can call `everyDotOrgDonateButton.initButtons()` without arguments

### Full configuration
If you need to customize aspects of the buttons, the function `initButtons` receive an object with the following properties:

```ts
  {
    // Button text
    label?: string;
    // Css classes to add to the button
    classes: string | string[];
    // Show the every.org icon inside the button
    withIcon: boolean;
    // Useful styling props
    bgColor?: string;
    textColor?: string;
    borderRadius?: string;
    fontSize?: string;
    padding?: string;
  }
```

For example: `everyDotOrgDonateButton.initButtons({ bgColor: 'orangered', fontSize: '18px' })`.

If you have set more than one button with links to every.org, this styles will apply to all of them.

If you need many buttons and customize them differently, take a look in the next section

## Create buttons individually
`initButtons` takes all the anchors elements with a link to every.org on your page and convert it to our styled button. If you need to individually inject a styled button on a container without the need of set a link you can use the `createButton` function.

You have to provide an `HTML Element` that will act as a container or a `CSS selector` to the container of the button.

### Use

```js
    <script>
      (function () {
        document.addEventListener("DOMContentLoaded", function () {
          document
            .querySelector("#edoDonateButtonScript")
            .addEventListener("load", () => {
              
              everyDotOrgDonateButton.createButton({
                nonprofitSlug: <slug of the every.org nonprofit>

                // You have to provide one of them.
                selector: // CSS selector of to get your container,
                element: // HTML Element,
              });
            });
        });

      })();
    </script>
    <script
      async
      defer
      id="edoDonateButtonScript"
      src="https://assets.every.org/dist/donate-button/0.2/index.js"
    ></script>
```

### Customize

Along with the required props, you can also customize the button using the following props:

```ts
  {
    // Button text
    label?: string;
    // Css classes to add to the button
    classes: string | string[];
    // Show the every.org icon inside the button
    withIcon: boolean;
    // Useful styling props
    bgColor?: string;
    textColor?: string;
    borderRadius?: string;
    fontSize?: string;
    padding?: string;
    target?: '_blank' | '_self' | '_parent' | '_top'
    onClick?: () => void
  }
```





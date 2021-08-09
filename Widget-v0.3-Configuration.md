## Minimum configuration

Providing only the `nonprofitSlug` is enough to have your widget running:

```tsx
everyDotOrgDonateButton.setOptions({
      nonprofitSlug: "your-slug",
  });
```

## Full configuration

Use this props to customize your widget.

```tsx
WidgetConfig = {
  // Every slug
	nonprofitSlug: string;

  // Whether or not to render Crypto donation flow instead of the normal 
  // donation flow
	crypto: boolean;

  // Whether or not show the country selector
	countrySelection: boolean;

	// Primary color used on the widget
	primaryColor: string;

  // Force the widget to display a specific language
	forceLanguage: string | false;
  
  // Default donation amount to show on the widget
	defaultDonationAmount?: number;

  // Array of supported currencies:
  /* 
    [{
      name: string // e.g USD
      symbol: string // e.g $
      minimumAmount: number // e.g 10
      countryCodes: string[] // Array of country codes that will use this currency
   }]
  */
	currencies: CurrencyOption[];

  // Default donation frequency: 'monthly' | 'once' | ''
	defaultFrequency: DonationFrequency;

  // Whether or not show the initial message
	showInitialMessage: boolean;

  // Array of info pages (FAQ, Donation Policy, etc)
  /* 
    [{
      key: string // e.g faq
      name: string // e.g FAQ
      source: string // It could be an url to a .md file or a plain markdown text
    }]
  */
	infoPages: InfoPage[];

  // Object that contains the values of the static text of the widget for each
  // language. 
	i18n: {en: Language} & Record<string, Partial<Language>>;

  // These props will be fetched automatically from Every based on the
  // nonprofitSlug. If you provide them, they will have precedence over 
  // the fetched data
	name: string;
	description: string;
	descriptionLong: string;
	logo: string;
	backgroundImage: string;



  // Different countries to select. This info will be fetched from Every in the future
  /* 
   [{
    id: string;
		name: string;
		// ISO Alpha-2 code
		countryCode: string;
		nameAndRegistration: string;
		description?: string;
		paymentMethods: PaymentMethod[]; 
   }]

    Possible paymentMethods values are: 
		'card'
		'applePay'
		'googlePay'
		'bank'
		'paypal'
		'crypto'
		'stock'
		'daf'
		'wire'
  */
	countries: DonationRecipient[];
};
```
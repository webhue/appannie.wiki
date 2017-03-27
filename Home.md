# Home
Basic documentation starts in the [README](https://github.com/webhue/appannie) file, while the Wiki adds more detail to every call. This page and it's subpages aims to make the connection between App Annie UI and the library.

This page focuses on the basics, but more complex calls are detailed on separate pages. See the list at the bottom.

Also make sure you read the [Terminology](https://support.appannie.com/hc/en-us/articles/204208804-4-Terminology-) page

# Metadata

Countries and currencies are one of the most basic units used by the API. Getting a list of available countries and currencies:

```python
>> api.meta().countries()
[{u'country_code': u'AD', u'country_name': u'Andorra'},
 {u'country_code': u'AE', u'country_name': u'United Arab Emirates'},
 ...
]

>> api.meta().currencies()
[{u'currency_code': u'AUD',
  u'full_name': u'Australian dollar',
  u'symbol': u'A$'},
 {u'currency_code': u'BGN',
  u'full_name': u'Bulgarian lev',
  u'symbol': u'\u043b\u0432'},
  ...
]
```

When using the API, pass the `country_code` and respectively `currency_code` values as parameters.

Sources:
* [https://support.appannie.com/hc/en-us/articles/204209024-1-Country-List-](https://support.appannie.com/hc/en-us/articles/204209024-1-Country-List-)
* [https://support.appannie.com/hc/en-us/articles/204209074-4-Currency-List](https://support.appannie.com/hc/en-us/articles/204209074-4-Currency-List)

# Platforms

'Platform' and 'market' terms are representing the same concept and they are usually on one of the two verticals: apps or ads. This means a market is either an app store or an advertising platform. Listing available platforms:

```python
# getting the supported ad platforms:
api.meta().verticals().get('ads')

# getting the supported app stores:
api.meta().verticals().get('apps')
# or alternatively:
api.meta().store().all()
```
The response looks like this:

```python
[{u'markets': [{u'market_code': u'ios', u'market_name': u'iOS Store'},
               {u'market_code': u'mac', u'market_name': u'Mac Store'},
               {u'market_code': u'google-play',
                u'market_name': u'Google Play'},
               ...
              ],
  u'vertical_code': u'apps',
  u'vertical_name': u'Apps'},
 {u'markets': [{u'market_code': u'aarki', u'market_name': u'Aarki'},
               {u'market_code': u'adbuddiz', u'market_name': u'Adbuddiz'},
               {u'market_code': u'adcolony', u'market_name': u'AdColony'},
               {u'market_code': u'admob', u'market_name': u'AdMob'},
               ...
              ],
  u'vertical_code': u'ads',
  u'vertical_name': u'Ads'}
]
```

`market_code` is the name you should pass when making calls which require a platform argument.

Source: [https://support.appannie.com/hc/en-us/articles/204209044-3-Market-List-](https://support.appannie.com/hc/en-us/articles/204209044-3-Market-List-)

# Devices

Each app store have a list of supported devices, used throughout the API. You can get the list like this:

```python
>> api.meta().store('ios').devices()
[{u'device_code': u'iphone', u'device_name': u'iPhone'},
 {u'device_code': u'ipad', u'device_name': u'iPad'}]
```

Use `device_code` when making calls.

Source: [https://support.appannie.com/hc/en-us/articles/204209054-5-Device-List](https://support.appannie.com/hc/en-us/articles/204209054-5-Device-List)

# App Store Categories

Each app store group their apps in categories. You can get a list of categories like this:

```python
>> api.meta().store('ios').categories()
{u'Overall': u'Overall',
 u'Overall > Books': u'Books',
 u'Overall > Education': u'Education',
 u'Overall > Entertainment': u'Entertainment',
 u'Overall > Finance': u'Finance',
 u'Overall > Kids > 5 & Under': u'5 & Under',
 ...
}
```

The keys of the returned dictionary represents the full path of that category, while the value is just the category name. When making API calls you must use the full path. The `Overall'` category is the root category and basically means "all categories", in all app stores.

Source: [https://support.appannie.com/hc/en-us/articles/204209034-2-Category-List-](https://support.appannie.com/hc/en-us/articles/204209034-2-Category-List-)

# Feeds

Apps are also segmented in the app stores by feeds (i.e., free apps, new apps). To get the list of available feeds use this code:

```python
>> api.meta().store('ios').feeds()
[{u'feed_code': u'free', u'feed_name': u'Free'},
 {u'feed_code': u'paid', u'feed_name': u'Paid'},
 {u'feed_code': u'grossing', u'feed_name': u'Grossing'}]
```

Use `feed_code` when making API calls using feeds.

Source: [https://support.appannie.com/hc/en-us/articles/204209064-6-Feed-List](https://support.appannie.com/hc/en-us/articles/204209064-6-Feed-List)

# Account

The expressions 'account connections' and 'accounts' are used interchangeably. Each account is associated with a unique platform. If the platform is an app store it will also have a publisher dimension. Getting the list of all accounts is easy:

```python
>> api.account().all()
[{u'account_id': 382823,
  u'account_name': u"McDonald's",
  u'account_status': u'OK',
  u'first_sales_date': u'2015-11-01',
  u'last_sales_date': u'2017-03-21',
  u'market': u'ios',
  u'publisher_name': u"McDonald's Usa, LLC - 85857756",
  u'vertical': u'apps'},
 ...
]
```

`account_id` is used in many other calls.

Source: [https://support.appannie.com/hc/en-us/articles/204208994-1-Account-Connections-List](https://support.appannie.com/hc/en-us/articles/204208994-1-Account-Connections-List)

# Publisher

A publisher is the company that is listed within the app stores that is responsible for releasing or publishing an app in the marketplace. A publisher can publish one or multiple apps in the app stores, and can be associated with one or more App Annie accounts.

TODO: find a way to extract a list of all available publishers.

# Apps

App and product are the same. Getting the apps associated with an account is shown below:

```python
>> api.account(382823).app().all()
[{u'device_codes': [u'iphone', u'ipad'],
  u'devices': [u'Universal'],
  u'first_sales_date': u'2015-11-01',
  u'icon': u'https://static-s.aa-cdn.net/img/ios/922103212/46ec2d3984b170c7f41480f81a5f0065',
  u'last_sales_date': u'2017-03-21',
  u'market': u'ios',
  u'product_id': 922103212,
  u'product_name': u"McDonald's",
  u'status': True},
 ...
]
```

`product_id` is used when making app-related calls.

Source: [https://support.appannie.com/hc/en-us/articles/204208964-2-Account-Connection-Product-List](https://support.appannie.com/hc/en-us/articles/204208964-2-Account-Connection-Product-List)

# Complex calls

TODO

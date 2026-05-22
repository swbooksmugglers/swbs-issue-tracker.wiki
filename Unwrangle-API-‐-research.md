Used the normalized ISBN-13 for:

```
https://www.amazon.com/STAR-WARS-DOCTOR-APHRA-FORTUNE/dp/1302923048?crid=22OVZIUGUMGUT&dib=eyJ2IjoiMSJ9.eXY-ocggXD82954gi5fs-A.KSYbHdYoCI_G8wiMHqGj-nVD4Qv7LPPMXCqjFd9vwCQ&dib_tag=se&keywords=978-1302923044&qid=1779458320&sprefix=978-1302923044%2Caps%2C373&sr=8-1
```

Unwrangle Request:

```
https://data.unwrangle.com/api/getter/?platform=amazon_search&search=9781302923044&country_code=us&page=1&api_key=321894c8e4f74d1e9db02579127e0b0b03f156bf
```


Unwrangle Response:

```
{
  "success": true,
  "platform": "amazon_search",
  "category_url": "https://www.amazon.com/s?k=9781302923044",
  "page": 1,
  "total_results": 1,
  "no_of_pages": 1,
  "result_count": 1,
  "results": [
    {
      "asin": "1302923048",
      "is_sponsored": false,
      "brand": null,
      "name": "STAR WARS: DOCTOR APHRA VOL. 1 - FORTUNE AND FATE",
      "url": "https://www.amazon.com/STAR-WARS-DOCTOR-APHRA-FORTUNE/dp/1302923048",
      "thumbnail": "https://m.media-amazon.com/images/I/81eAvuMpCUL._AC_SL1500.jpg",
      "rating": 4.5,
      "total_ratings": null,
      "price": 21.98,
      "list_price": null,
      "price_per_unit": null,
      "typical_price": null,
      "currency": "USD",
      "currency_symbol": "$",
      "offer_info": null,
      "is_prime": false,
      "shipping_info": [
        "Part of: Star Wars: Doctor Aphra (2020-2024)|byAlyssa Wong|Jan 26, 2021"
      ],
      "retailer_badge": null,
      "seller_info": null,
      "more_buying_choices": {
        "heading": "More Buying Choices",
        "offer_text": "$4.50(5+ used & new offers)",
        "offer_link": "https://www.amazon.com/gp/offer-listing/1302923048/ref=sr_1_1_olp?keywords=9781302923044&crid=GTIPV9PJR5GE&sprefix=97%252Caps%252C292&dib_tag=se&dib=eyJ2IjoiMSJ9.eXY-ocggXD82954gi5fs-A.nGanghmc8T62PK9WAuRGJABzBwl61QxKs3I-3jwJ6zU&qid=1779458781&sr=8-1"
      }
    }
  ],
  "meta_data": {
    "brand_filter_urls": [],
    "delivery_zipcode": "20146"
  },
  "credits_used": 1,
  "remaining_credits": 96
}
```
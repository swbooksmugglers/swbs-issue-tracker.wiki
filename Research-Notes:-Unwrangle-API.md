Used the normalized ISBN-13 for:

```
https://www.amazon.com/STAR-WARS-DOCTOR-APHRA-FORTUNE/dp/1302923048?crid=22OVZIUGUMGUT&dib=eyJ2IjoiMSJ9.eXY-ocggXD82954gi5fs-A.KSYbHdYoCI_G8wiMHqGj-nVD4Qv7LPPMXCqjFd9vwCQ&dib_tag=se&keywords=978-1302923044&qid=1779458320&sprefix=978-1302923044%2Caps%2C373&sr=8-1
```

## Amazon Search

Request:

```
https://data.unwrangle.com/api/getter/?platform=amazon_search&search=9781302923044&country_code=us&page=1&api_key=321894c8e4f74d1e9db02579127e0b0b03f156bf
```

Response:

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

## Amazon Product Page

Request:

```
https://data.unwrangle.com/api/getter/?platform=amazon_detail&asin=1302923048&country_code=us&api_key=321894c8e4f74d1e9db02579127e0b0b03f156bf
```

Response:

```
{
  "success": true,
  "platform": "amazon_detail",
  "url": "https://www.amazon.com/product/dp/1302923048",
  "result_count": 1,
  "detail": {
    "name": "STAR WARS: DOCTOR APHRA VOL. 1 - FORTUNE AND FATE",
    "brand": null,
    "url": "https://www.amazon.com/product/dp/1302923048",
    "asin": "1302923048",
    "deal_badge": null,
    "listing_id": "1302923048",
    "price": 21.98,
    "price_reduced": null,
    "price_per_unit": null,
    "currency": "USD",
    "currency_symbol": "$",
    "buying_offers": [
      {
        "offer_type": "Buy New",
        "offer_description": "21.98 21.98FREE deliveryThursday, May 28on orders shipped by Amazon over  35Ships from:AmazonSold by:Store Mercy",
        "price": 21.98,
        "seller": "Store Mercy"
      },
      {
        "offer_type": "Used - Very Good",
        "offer_description": "9.49 9.49FREE deliveryMay 26 - 28Ships from:bookoutlet1Sold by:bookoutlet1",
        "price": 9.49,
        "seller": "bookoutlet1"
      }
    ],
    "other_sellers": {
      "text": "New & Used (14) from",
      "link": "https://www.amazon.com/gp/offer-listing/1302923048/ref=dp_olp_ALL_mbc?ie=UTF8&condition=ALL"
    },
    "rating": 4.5,
    "total_ratings": 335,
    "past_month_sales": null,
    "is_prime": true,
    "shipping_info": [
      "FREE delivery Thursday, May 28 on orders shipped by Amazon over $35",
      "Or Prime members get FREE delivery Sunday, May 24. Order within 3 hrs 16 mins. Join Prime"
    ],
    "delivery_zipcode": "20170",
    "addon_offers": [],
    "pay_later_offers": [],
    "max_quantity": null,
    "variant": {},
    "categories": [
      {
        "name": "Books",
        "url": "https://www.amazon.com/books-used-books-textbooks/b/ref=dp_bc_1"
      },
      {
        "name": "Comics & Graphic Novels",
        "url": "https://www.amazon.com/Comics-Graphic-Novels-Books/b/ref=dp_bc_2"
      },
      {
        "name": "Graphic Novels",
        "url": "https://www.amazon.com/Graphic-Novels-Comics-Books/b/ref=dp_bc_3"
      },
      {
        "name": "Science Fiction",
        "url": "https://www.amazon.com/Science-Fiction-Graphic-Novels-Books/b/ref=dp_bc_4"
      }
    ],
    "main_image": "https://m.media-amazon.com/images/I/81eAvuMpCUL._AC_SL1500.jpg",
    "images": [
      "https://m.media-amazon.com/images/I/81eAvuMpCUL._AC_SL1500.jpg",
      "https://m.media-amazon.com/images/I/41QeK9oD6gL._SX38_SY50_CR,0,0,38,50_._AC_SL1500.jpg",
      "https://m.media-amazon.com/images/I/51sQrI9KYbL._SX38_SY50_CR,0,0,38,50_._AC_SL1500.jpg",
      "https://images-na.ssl-images-amazon.com/images/G/01/x-locale/common/grey-pixel.gif",
      "https://m.media-amazon.com/images/I/51sQrI9KYbL._SY445_SX342_FMwebp_._AC_SL1500.jpg"
    ],
    "labelled_images": [],
    "overview": [],
    "features": [],
    "top_brand_snapshot": [],
    "details_table": [
      {
        "name": "Publisher",
        "value": "LicensedPublishing"
      },
      {
        "name": "Publicationdate",
        "value": "January26,2021"
      },
      {
        "name": "Language",
        "value": "English"
      },
      {
        "name": "Printlength",
        "value": "120pages"
      },
      {
        "name": "ISBN-10",
        "value": "1302923048"
      },
      {
        "name": "ISBN-13",
        "value": "978-1302923044"
      },
      {
        "name": "ItemWeight",
        "value": "7.8ounces"
      },
      {
        "name": "Dimensions",
        "value": "6.61x0.24x10.16inches"
      },
      {
        "name": "PartofSeries",
        "value": "StarWarsDoctorAphra(2020-2024)"
      },
      {
        "name": "Gradelevel",
        "value": "4andup"
      },
      {
        "name": "BestSellersRank",
        "value": "#520,766inBooks(SeeTop100inBooks)#893inScienceFictionGraphicNovels(Books)#982inMediaTie-InGraphicNovels"
      },
      {
        "name": "CustomerReviews",
        "value": "4.54.5outof5stars(335)"
      }
    ],
    "technical_details": [],
    "bestseller_ranks": [
      {
        "name": "See Top 100 in Books",
        "url": "https://www.amazon.com/gp/bestsellers/books/ref=pd_zg_ts_books",
        "rank": 520766
      },
      {
        "name": "Science Fiction Graphic Novels (Books)",
        "url": "https://www.amazon.com/gp/bestsellers/books/4394/ref=pd_zg_hrsr_books",
        "rank": 893
      },
      {
        "name": "Media Tie-In Graphic Novels",
        "url": "https://www.amazon.com/gp/bestsellers/books/7421472011/ref=pd_zg_hrsr_books",
        "rank": 982
      }
    ],
    "seller_name": "Store Mercy",
    "seller_url": "https://www.amazon.com/gp/help/seller/at-a-glance.html/ref=dp_merchant_link?ie=UTF8&seller=A3PGXRZOM09X15&asin=1302923048&ref_=dp_merchant_link&isAmazonFulfilled=1",
    "variants": {},
    "rating_distribution": {
      "5 star": "70%",
      "4 star": "19%",
      "3 star": "8%",
      "2 star": "1%",
      "1 star": "2%"
    },
    "reviews_summary": null,
    "review_aspects": [],
    "top_reviews": [],
    "policy_badges": [],
    "product_videos": [],
    "product_guides": [],
    "warranty_and_support": {
      "return_policy": null,
      "return_policy_link": null,
      "product_warranty": null,
      "product_warranty_link": null
    },
    "from_the_manufacturer": {},
    "small_business": false,
    "in_stock": true
  },
  "credits_used": 1,
  "remaining_credits": 94
}
```
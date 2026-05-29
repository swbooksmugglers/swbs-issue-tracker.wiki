# ScraperAPI



Using the `Structured Data API Endpoints` option.

## Amazon Search

Request:

```
import requests

payload = { 'api_key': '<api-key>', 'query': '‎9781302923044', 'country_code': 'us', 'tld': 'com' }
r = requests.get('https://api.scraperapi.com/structured/amazon/search/v1', params=payload)
print(r.text)
```

Response

```
{
  "results": [
    {
      "type": "search_product",
      "position": 1,
      "asin": "1302923048",
      "name": "STAR WARS: DOCTOR APHRA VOL. 1 - FORTUNE AND FATE",
      "image": "https://m.media-amazon.com/images/I/81eAvuMpCUL.jpg",
      "has_prime": false,
      "is_best_seller": false,
      "is_amazon_choice": false,
      "is_limited_deal": false,
      "stars": 4.5,
      "total_reviews": 335,
      "url": "https://www.amazon.com/STAR-WARS-DOCTOR-APHRA-FORTUNE/dp/1302923048/ref=sr_1_1?dib=eyJ2IjoiMSJ9.eXY-ocggXD82954gi5fs-A.TzQFpxhgEcYPlMafkhznDl3GYoNoGj4Aewn5E8HGVQo&dib_tag=se&keywords=%E2%80%8E9781302923044&qid=1779463396&sr=8-1",
      "availability_quantity": 1,
      "spec": {},
      "price_string": "$21.98$0.00",
      "price_symbol": "$",
      "price": 21.98
    }
  ],
  "explore_more_items": [],
  "next_pages": []
}
```


## Amazon Product

Request:

```
import requests

payload = { 'api_key': '<api-key>', 'asin': '1302923048', 'country_code': 'us', 'tld': 'com' }
r = requests.get('https://api.scraperapi.com/structured/amazon/product/v1', params=payload)
print(r.text)

```

Response:

```
{
  "name": "STAR WARS: DOCTOR APHRA VOL. 1 - FORTUNE AND FATE",
  "product_information": {
    "publisher": "‎Licensed Publishing",
    "publication_date": "‎January 26, 2021",
    "language": "‎English",
    "print_length": "‎120 pages",
    "isbn_10": "‎1302923048",
    "isbn_13": "‎978-1302923044",
    "item_weight": "‎7.8 ounces",
    "dimensions": "‎6.61 x 0.24 x 10.16 inches",
    "part_of_series": "‎Star Wars",
    "grade_level": "‎4 and up",
    "best_sellers_rank": [
      "#521,307 in Books (See Top 100 in Books)",
      "#893 in Science Fiction Graphic Novels (Books)",
      "#982 in Media Tie-In Graphic Novels"
    ],
    "customer_reviews": {
      "ratings_count": 335,
      "stars": 4.5
    }
  },
  "brand": "by  Alyssa Wong  (Author)",
  "brand_url": null,
  "full_description": "Collects Star Wars: Doctor Aphra (2020) #1-5. The rogue archaeologist returns with a new crew and a new mission! With the Rebel Alliance on the run after their defeat at the Battle of Hoth, it's never been a more dangerous time for outlaws and scoundrels. But after a string of bad luck and near escapes, Doctor Aphra is back on the job - hunting the score of a lifetime that's too good to pass up. To find the cursed Rings of Vaale, Aphra will need a crew of treasure hunters the likes of which the galaxy has never seen! But Ronen Tagge, heir to the powerful Tagge family, also has his eyes on the prize. Do Aphra and her team stand a chance at gaining fortune and glory? Or could there be a traitor in their midst?",
  "pricing": "$21.98",
  "shipping_price": "FREE",
  "shipping_time": "Wednesday, May 27",
  "shipping_condition": "Wednesday, May 27",
  "shipping_details_url": "/gp/aag/details/?seller=A2BGF8VYLBKMN3&sshmPath=shipping-rates",
  "availability_quantity": 1,
  "availability_status": "Only 1 left in stock - order soon.",
  "is_coupon_exists": false,
  "images": [
    "https://m.media-amazon.com/images/I/51sQrI9KYbL.jpg",
    "https://m.media-amazon.com/images/I/41QeK9oD6gL.jpg"
  ],
  "high_res_images": [
    "https://m.media-amazon.com/images/I/81eAvuMpCUL._SL1500_.jpg",
    "https://m.media-amazon.com/images/I/61NpVB3cyPL._SL1500_.jpg"
  ],
  "product_category": "Books›Comics & Graphic Novels›Graphic Novels›Science Fiction",
  "average_rating": 4.5,
  "total_reviews": 335,
  "seller_id": "A3PGXRZOM09X15",
  "seller_name": "Store Mercy",
  "ships_from": "Amazon \n                                                            Amazon          Ships from       Amazon",
  "sold_by": "Store Mercy",
  "sold_by_link": "https://www.amazon.com/gp/help/seller/at-a-glance.html/ref=dp_merchant_link?ie=UTF8&seller=A3PGXRZOM09X15&asin=1302923048&ref_=dp_merchant_link&isAmazonFulfilled=1",
  "fulfilled_by_amazon": true,
  "aplus_present": false,
  "total_ratings": 335,
  "5_star_percentage": 70,
  "4_star_percentage": 19,
  "3_star_percentage": 8,
  "2_star_percentage": 1,
  "1_star_percentage": 2,
  "reviews": []
}
```
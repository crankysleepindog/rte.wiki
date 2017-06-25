# High Level Game Plan

# About

This project is an API that will serve back places that do or do not offer certain dietary restrictions on the menu.

# How it will work

Scrape Foursquare API to grab list of places. For each place, scrape menu and store in a db w/schema optimized for searching for restrictions. 

**TENTATIVE SCHEMA**

```
{
  "searchKeywords": {
    "chicken": {
      menuItems: [menuItemId]
    }
  },
  "menuItems": {
    "chicken_satay": {
      menuItemId,
      placeid: [ placeId ]
    },
    "chicken salad": {
      menuItemId,
     placeid: [ placeId ] 
    }
  }
}
```

# Game Plan

1. Write script that will connect to foursquare and pull in placeids
2. Write script that will connect to foursquare, take placeid and return menu for that id
3. Get firebase going, set it up, configure etc
4. Write script that takes output of (2) and inserts into firebase with appropriate structure
5. write api endpoints
6. deploy + write docs

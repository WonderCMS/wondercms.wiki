## Default database.js
- **database.js** file is generated the first time you visit your website
- database.js is structured in JSON
```
{
    "config": {
        "dbVersion": "2.6.0",
        "siteTitle": "Website title",
        "theme": "default",
        "defaultPage": "home",
        "login": "loginURL",
        "password": "$2y$10$PiPyXrTMnM0R9TyYKtwLAevXju09kueD3OhA7kXV.0xJ3IWZrl7.O",
        "menuItems": {
            "0": {
                "name": "Home",
                "slug": "home",
                "visibility": "show"
            },
            "1": {
                "name": "Example",
                "slug": "example",
                "visibility": "show"
            }
        }
    },
    "pages": {
        "404": {
            "title": "404",
            "keywords": "404",
            "description": "404",
            "content": "Sorry, page not found. :("
        },
        "home": {
            "title": "Home",
            "keywords": "Keywords, are, good, for, search, engines",
            "description": "A short description is also good.",
            "content": "Home page content"
        },
        "example": {
            "title": "Example",
            "keywords": "Keywords, are, good, for, search, engines",
            "description": "A short description is also good.",
            "content": "Example page content"
        }
    },
    "blocks": {
        "subside": {
            "content": "Static block called subside."
        },
        "footer": {
            "content": "&copy;2018 Your website"
        }
    }
}
```
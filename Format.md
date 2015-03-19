Each board is encoded as a JSON object.

Top-level structure should be following:

```javascript
{
  "version": 2
  "board": {
    "name": "hacker paradise"
  },
  "tabs": [
    >> a list of tab objects here <<
  ],
}
```

Each tab has following structure:

```javascript
{
  "id": "docs",
  "label": "Docs",
  "kind": "iframe",
  "content": {
    >> content dependent on tab kind <<
  }
}
```

We support several tab kinds e.g. `iframe`, `gist`, `inkpad` and our special `people`. 
Please look at [fb.binaryage.com/#/board/sample](http://fb.binaryage.com/#/board/sample) to see kitchen-sink of various examples.

For example simple people tab might look like this:

```javascript
{
  "id": "people",
  "label": "People",
  "kind": "people",
  "content": [
    {
      "id": "tony",
      "bio": {
        "about": "I'm a developer. I hack Mac apps in <a href='http://binaryage.com'>binaryage</a> for living. I do web development and other experiments for fun. I consider myself being a <a href='http://www.startupsfortherestofus.com/'>micropreneur</a>. And I'm a passionate bitcoiner.",
        "country": "cz",
        "email": "antonin@hildebrand.cz",
        "full-name": "Antonin Hildebrand",
        "name": "Tony",
        "phone": "+84 0935 765830",
        "photo": {
          "url": "https://dl.dropboxusercontent.com/u/559047/hacker-paradise-people/tony.jpg"
        }
      },
      "social": [
        "facebook|antonin.hildebrand",
        "linkedin|hildebrand",
        "github|darwin",
        "twitter|dr_win",
        "reddit|dr_win",
        "hacker-news|dr_win",
        "flickr|woid",
        "lastfm|woid",
        "http://about.me/darwin",
        "http://www.binaryage.com"
      ],
      "tags": [
        "objective-c",
        "c++",
        "clojure",
        "coffeescript",
        "javascript",
        "ruby",
        "bitcoin",
        "startups"
      ]
    },
    {
      "id": "alexey",
      "bio": {
        "about": "I was working as a software mercenary in SF for the past year and a half and decided to <a href='http://alexeymk.com/2014/07/03/when-visas-turn-into-pumpkins.html'>taking a year off and travel</a>. I'm half way done. I'm a generalist web-stack engineer, here to help debug or answer questions/generally be helpful about Python, Ruby and JavaScript/CoffeeScript. I was also a TA in college, so I am happy to talk shop about CS fundamentals, data structures, algorithms, all that jazz. I'm also bringing a few Euro-style board games games and will be looking for opportunities to go cycling, rock climbing and surfing throughout the trip.",
        "country": "ua",
        "full-name": "Alexey Komissarouk",
        "name": "Alexey",
        "photo": {
          "url": "https://dl.dropboxusercontent.com/u/559047/hacker-paradise-people/alexey.jpg"
        }
      },
      "social": [
        "facebook|alexeymk",
        "http://about.alexeymk.com"
      ],
      "tags": [
        "organizers",
        "python",
        "ruby",
        "javascript",
        "coffeescript",
        "programming",
        "algorithms",
        "board games",
        "cycling",
        "climbing",
        "surfing"
      ]
    }    
  ]
}
```


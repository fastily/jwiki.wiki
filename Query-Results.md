# Example Query Results

### categorymembers
`/w/api.php?action=query&list=categorymembers&format=json&cmtitle=Category%3ATest`

```
{
    "batchcomplete": "",
    "query": {
        "categorymembers": [
            {
                "pageid": 29283777,
                "ns": 2,
                "title": "User:7/namespace redirect.js"
            },
            {
                "pageid": 27332784,
                "ns": 2,
                "title": "User:Gary/namespace redirect.js"
            }
        ]
    }
}
```

### revisions
`/w/api.php?action=query&prop=revisions&format=json&rvlimit=2&titles=Main%20Page`

```
{
    "continue": {
        "rvcontinue": "20150531173045|664887812",
        "continue": "||"
    },
    "query": {
        "pages": {
            "15580374": {
                "pageid": 15580374,
                "ns": 0,
                "title": "Main Page",
                "revisions": [
                    {
                        "revid": 688747750,
                        "parentid": 664887982,
                        "user": "Edokter",
                        "timestamp": "2015-11-02T20:46:05Z",
                        "comment": "Match banner padding with other panels/tables"
                    },
                    {
                        "revid": 664887982,
                        "parentid": 664887812,
                        "minor": "",
                        "user": "SlimVirgin",
                        "timestamp": "2015-05-31T17:32:11Z",
                        "comment": "Reverted edits by [[Special:Contribs/SlimVirgin|SlimVirgin]] ([[User talk:SlimVirgin|talk]]) to last version by Tim Starling (WMF)"
                    }
                ]
            }
        }
    }
}
```


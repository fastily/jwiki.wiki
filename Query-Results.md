# Example Query Results

### list=users
`/w/api.php?action=query&list=users&format=json&usprop=groups&ususers=Fastily%7CFastilyClone`

```
{
    "batchcomplete": "",
    "query": {
        "users": [
            {
                "userid": 14913,
                "name": "Fastily",
                "groups": [
                    "sysop",
                    "*",
                    "user",
                    "autoconfirmed",
                    "patroller"
                ]
            },
            {
                "userid": 29880,
                "name": "FastilyClone",
                "groups": [
                    "*",
                    "user",
                    "autoconfirmed",
                    "patroller"
                ]
            }
        ]
    }
}
```
### list=categorymembers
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

### prop=revisions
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

### prop=globalusage
`/w/api.php?action=query&prop=globalusage&format=json&gulimit=3&titles=File%3ABlackberry2500px.JPG%7CFile%3ABayleaf3800ppx.JPG`

```
{
    "continue": {
        "gucontinue": "Bayleaf3800ppx.JPG|pamwiki|15475",
        "continue": "||"
    },
    "query": {
        "pages": {
            "6793043": {
                "pageid": 6793043,
                "ns": 6,
                "title": "File:Bayleaf3800ppx.JPG",
                "globalusage": [
                    {
                        "title": "\u0924\u0947\u091c_\u092a\u0924\u094d\u0924\u093e_(\u092c\u0947_\u0932\u0940\u092b)",
                        "wiki": "hi.wikipedia.org",
                        "url": "https://hi.wikipedia.org/wiki/%E0%A4%A4%E0%A5%87%E0%A4%9C_%E0%A4%AA%E0%A4%A4%E0%A5%8D%E0%A4%A4%E0%A4%BE_(%E0%A4%AC%E0%A5%87_%E0%A4%B2%E0%A5%80%E0%A4%AB)"
                    },
                    {
                        "title": "\uc6d4\uacc4\uc218",
                        "wiki": "ko.wikipedia.org",
                        "url": "https://ko.wikipedia.org/wiki/%EC%9B%94%EA%B3%84%EC%88%98"
                    },
                    {
                        "title": "Laurb\u00e6r",
                        "wiki": "no.wikipedia.org",
                        "url": "https://no.wikipedia.org/wiki/Laurb%C3%A6r"
                    }
                ]
            },
            "28045708": {
                "pageid": 28045708,
                "ns": 6,
                "title": "File:Blackberry2500px.JPG",
                "globalusage": []
            }
        }
    }
}
```

### prop=pageprops (exists)
`/w/api.php?action=query&prop=pageprops&format=json&ppprop=missing&titles=Blah%7CMain%20Page%7CTesting62348%7CYGTHSD`

```
{
    "batchcomplete": "",
    "query": {
        "pages": {
            "-1": {
                "ns": 0,
                "title": "Testing62348",
                "missing": ""
            },
            "-2": {
                "ns": 0,
                "title": "YGTHSD",
                "missing": ""
            },
            "10468424": {
                "pageid": 10468424,
                "ns": 0,
                "title": "Blah"
            },
            "15580374": {
                "pageid": 15580374,
                "ns": 0,
                "title": "Main Page"
            }
        }
    }
}
```


### prop=categories
`/w/api.php?action=query&prop=categories&format=json&cllimit=4&titles=Main%20page%7C35%7CWikipedia%3ASandbox`

```
{
    "continue": {
        "clcontinue": "217225|Main_Page",
        "continue": "||"
    },
    "query": {
        "pages": {
            "35253": {
                "pageid": 35253,
                "ns": 0,
                "title": "35",
                "categories": [
                    {
                        "ns": 14,
                        "title": "Category:35"
                    },
                    {
                        "ns": 14,
                        "title": "Category:All articles with unsourced statements"
                    },
                    {
                        "ns": 14,
                        "title": "Category:Articles with unsourced statements from November 2015"
                    },
                    {
                        "ns": 14,
                        "title": "Category:Use mdy dates from February 2011"
                    }
                ]
            },
            "217225": {
                "pageid": 217225,
                "ns": 0,
                "title": "Main page"
            },
            "16283969": {
                "pageid": 16283969,
                "ns": 4,
                "title": "Wikipedia:Sandbox"
            }
        }
    }
}
```

### prop=duplicatefiles
`/w/api.php?action=query&prop=duplicatefiles&format=json&titles=File%3AFastilyTest.svg%7CFile%3AFastilyTest.png`

```
{
    "batchcomplete": "",
    "query": {
        "pages": {
            "84244": {
                "pageid": 84244,
                "ns": 6,
                "title": "File:FastilyTest.png"
            },
            "84243": {
                "pageid": 84243,
                "ns": 6,
                "title": "File:FastilyTest.svg",
                "duplicatefiles": [
                    {
                        "name": "FastilyTestCopy.svg",
                        "user": "Fastily",
                        "timestamp": "2015-10-22T03:06:23Z"
                    }
                ]
            }
        }
    }
}
```

### prop=images (imagelinks)
`/w/api.php?action=query&prop=images&format=json&imlimit=3&titles=User%3AFastily%2FSandbox%2FPage%7CUser%3AFastily%2FSandbox%2FImageLinks`

```
{
    "continue": {
        "imcontinue": "84245|FastilyTest.svg",
        "continue": "||"
    },
    "query": {
        "pages": {
            "84245": {
                "pageid": 84245,
                "ns": 2,
                "title": "User:Fastily/Sandbox/ImageLinks",
                "images": [
                    {
                        "ns": 6,
                        "title": "File:FastilyTest.png"
                    }
                ]
            },
            "84231": {
                "pageid": 84231,
                "ns": 2,
                "title": "User:Fastily/Sandbox/Page",
                "images": [
                    {
                        "ns": 6,
                        "title": "File:FastilyTest.png"
                    },
                    {
                        "ns": 6,
                        "title": "File:FastilyTest.svg"
                    }
                ]
            }
        }
    }
}
```

### prop=links
`/w/api.php?action=query&prop=links&format=json&pllimit=3&titles=User%3AFastily%2FSandbox%2FLink%7CUser%3AFastily%2FSandbox%2FLink%2F3`

```
{
    "continue": {
        "plcontinue": "86516|2|Fastily/Sandbox/Link/4",
        "continue": "||"
    },
    "query": {
        "pages": {
            "86516": {
                "pageid": 86516,
                "ns": 2,
                "title": "User:Fastily/Sandbox/Link",
                "links": [
                    {
                        "ns": 2,
                        "title": "User:Fastily/Sandbox/Link/1"
                    },
                    {
                        "ns": 2,
                        "title": "User:Fastily/Sandbox/Link/2"
                    },
                    {
                        "ns": 2,
                        "title": "User:Fastily/Sandbox/Link/3"
                    }
                ]
            },
            "86518": {
                "pageid": 86518,
                "ns": 2,
                "title": "User:Fastily/Sandbox/Link/3"
            }
        }
    }
}
```

### prop=revision (content)
`/w/api.php?action=query&prop=revisions&format=json&rvprop=content&titles=User%3AFastily%2FSandbox%2FLink%7CUser%3AFastily%2FSandbox%2FLink%2F3`

```
{
    "batchcomplete": "",
    "query": {
        "pages": {
            "86516": {
                "pageid": 86516,
                "ns": 2,
                "title": "User:Fastily/Sandbox/Link",
                "revisions": [
                    {
                        "contentformat": "text/x-wiki",
                        "contentmodel": "wikitext",
                        "*": "*[[/1]]\n*[[/2]] \u2190 links to 1\n*[[/3]] \u2190 links to 1, 2\n*[[/4]] \u2190 redirect to 1\n*[[/5]] \u2190 links to 4\n*[[/6]] \u2190 links to 4, 5"
                    }
                ]
            },
            "86518": {
                "pageid": 86518,
                "ns": 2,
                "title": "User:Fastily/Sandbox/Link/3",
                "revisions": [
                    {
                        "contentformat": "text/x-wiki",
                        "contentmodel": "wikitext",
                        "*": "*[[User:Fastily/Sandbox/Link/1]]\n*[[User:Fastily/Sandbox/Link/2]]"
                    }
                ]
            }
        }
    }
}
```

### prop=templates
`/w/api.php?action=query&prop=templates&format=json&tllimit=3&titles=Sandbox%7CMain%20Page`

```
{
    "continue": {
        "tlcontinue": "1291991|10|Disambiguation",
        "continue": "||"
    },
    "query": {
        "pages": {
            "15580374": {
                "pageid": 15580374,
                "ns": 0,
                "title": "Main Page"
            },
            "1291991": {
                "pageid": 1291991,
                "ns": 0,
                "title": "Sandbox",
                "templates": [
                    {
                        "ns": 10,
                        "title": "Template:Active editnotice"
                    },
                    {
                        "ns": 10,
                        "title": "Template:Category handler"
                    },
                    {
                        "ns": 10,
                        "title": "Template:Disambig"
                    }
                ]
            }
        }
    }
}
```


### prop=linkshere
`/w/api.php?action=query&prop=linkshere&format=json&lhlimit=3&titles=User%3AFastily%2FSandbox%2FLink%2F1%7CUser%3AFastily%2FSandbox%2FLink%2F6`

```
{
    "continue": {
        "lhcontinue": "Fastily/Sandbox/Link/1|86519",
        "continue": "||"
    },
    "query": {
        "pages": {
            "86515": {
                "pageid": 86515,
                "ns": 2,
                "title": "User:Fastily/Sandbox/Link/1",
                "linkshere": [
                    {
                        "pageid": 86516,
                        "ns": 2,
                        "title": "User:Fastily/Sandbox/Link"
                    },
                    {
                        "pageid": 86517,
                        "ns": 2,
                        "title": "User:Fastily/Sandbox/Link/2"
                    },
                    {
                        "pageid": 86518,
                        "ns": 2,
                        "title": "User:Fastily/Sandbox/Link/3"
                    }
                ]
            },
            "86521": {
                "pageid": 86521,
                "ns": 2,
                "title": "User:Fastily/Sandbox/Link/6"
            }
        }
    }
}
```


### prop=transcludedin
`/w/api.php?action=query&prop=transcludedin&format=json&tiprop=title&tilimit=2&titles=Template%3AFastilyTest%7CUser%3AFastily%2FSandbox%2FT%2F1`

```
{
    "batchcomplete": "",
    "query": {
        "pages": {
            "84284": {
                "pageid": 84284,
                "ns": 2,
                "title": "User:Fastily/Sandbox/T/1",
                "transcludedin": [
                    {
                        "ns": 2,
                        "title": "User:Fastily/Sandbox/T"
                    }
                ]
            },
            "84283": {
                "pageid": 84283,
                "ns": 10,
                "title": "Template:FastilyTest",
                "transcludedin": [
                    {
                        "ns": 2,
                        "title": "User:Fastily/Sandbox/T"
                    }
                ]
            }
        }
    }
}
```

### prop=categoryinfo
`/w/api.php?action=query&prop=categoryinfo&format=json&titles=Category%3A35%7CCategory%3ATest%7CCategory%3A23U874`

```
{
    "batchcomplete": "",
    "query": {
        "pages": {
            "-1": {
                "ns": 14,
                "title": "Category:23U874",
                "missing": ""
            },
            "898270": {
                "pageid": 898270,
                "ns": 14,
                "title": "Category:35",
                "categoryinfo": {
                    "size": 8,
                    "pages": 2,
                    "files": 0,
                    "subcats": 6
                }
            },
            "48191459": {
                "pageid": 48191459,
                "ns": 14,
                "title": "Category:Test",
                "categoryinfo": {
                    "size": 2,
                    "pages": 2,
                    "files": 0,
                    "subcats": 0
                }
            }
        }
    }
}
```


### prop=imageinfo
`/w/api.php?action=query&prop=imageinfo&format=json&iiprop=canonicaltitle%7Curl%7Csize&titles=File%3AFastilyTest.png%7CFile%3AFastilyTest.svg%7CFile%3A239847.svg`

```
{
    "batchcomplete": "",
    "query": {
        "pages": {
            "-1": {
                "ns": 6,
                "title": "File:239847.svg",
                "missing": "",
                "imagerepository": ""
            },
            "84244": {
                "pageid": 84244,
                "ns": 6,
                "title": "File:FastilyTest.png",
                "imagerepository": "local",
                "imageinfo": [
                    {
                        "size": 813,
                        "width": 150,
                        "height": 139,
                        "canonicaltitle": "File:FastilyTest.png",
                        "url": "https://upload.wikimedia.org/wikipedia/test/5/5c/FastilyTest.png",
                        "descriptionurl": "https://test.wikipedia.org/wiki/File:FastilyTest.png"
                    }
                ]
            },
            "84243": {
                "pageid": 84243,
                "ns": 6,
                "title": "File:FastilyTest.svg",
                "imagerepository": "local",
                "imageinfo": [
                    {
                        "size": 876,
                        "width": 512,
                        "height": 477,
                        "canonicaltitle": "File:FastilyTest.svg",
                        "url": "https://upload.wikimedia.org/wikipedia/test/f/f7/FastilyTest.svg",
                        "descriptionurl": "https://test.wikipedia.org/wiki/File:FastilyTest.svg"
                    }
                ]
            }
        }
    }
}
```


### redirects=
`/w/api.php?action=query&format=json&titles=The%20matrix%7CSandbox&redirects=`

```
{
    "batchcomplete": "",
    "query": {
        "redirects": [
            {
                "from": "The matrix",
                "to": "The Matrix"
            }
        ],
        "pages": {
            "1291991": {
                "pageid": 1291991,
                "ns": 0,
                "title": "Sandbox"
            },
            "30007": {
                "pageid": 30007,
                "ns": 0,
                "title": "The Matrix"
            }
        }
    }
}
```
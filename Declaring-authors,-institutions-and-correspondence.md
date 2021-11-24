There are a couple of ways to declare authorship, corresponding author and institutions in academic-pandoc

# Declaring authors and institutions

If you do not want to declare any authors, just remove the part of the header.

If you have only one author, no institutes and do not want to declare your email adress the following header is sufficient:

```
...
author: John Doe
...
```

If you have multiple authors, name them as a yaml list:
```
...
authors:
    - John Doe
    - Jane Doe
    - Me
...
```

If you want to give multiple authors corresponding institutes, do the following:
```
...
authors:
    - John Doe:
        institute: Harvard University
    - Jane Doe:
        institute: University of Wuppertal
    - Me:
        institute: My Private Research Facility
...
```

If you have mulitple authors from the same institution, do this:
```
...
authors:
    - John Doe:
        institute: harv
    - Jane Doe:
        institute: wupp
    - Me:
        institute: wupp
        
institutes:
    harv: Harvard University
    wupp: University of Wuppertal
...
```

If authors are affiliated at multiple institutes, you can do the following:
```
...
authors:
    - John Doe:
        institute: harv
    - Jane Doe:
        institute: [wupp, harv]
    - Me:
        institute: wupp
        
institutes:
    harv: Harvard University
    wupp: University of Wuppertal
...
```

# Declare corresponding authors

If you want to declare one or more corresponding authors, set the email address and correspondence fields for the respective authors:
```
...
authors:
    - John Doe:
        institute: harv
        email: johndoe@harvard.com
        correspondence: yes
    - Jane Doe:
        email: jane.doe@wuppertal.com
        correspondence: yes
        institute: [wupp, harv]
    - Me:
        institute: wupp
        
institutes:
    harv: Harvard University
    wupp: University of Wuppertal
...
```
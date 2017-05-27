# Overview of internals

## Dictionary conceptual structure
    +----+ ¹    +---------------+
    |Word| ----<| Translation   |
    +----*      +---------------+
                |is_problematic |
                |prevalence     |
                |tags [optional]|
                +---------------+

A word can have many translations, which can be single words or phrases. Translations can have these properties:
- is_problematic: indicates that using this translation may warrant sentence review.
- prevalence: indicates the likelihood that this particular translation is more appropriate than the alternatives (only useful, if there are alternative translations)
- tags: list of additional strings, that might convey useful information, maybe

Example in code:

    {"tulkojums":[
        {transl:"translation",is_problematic:True,prevalence:10,tags:["A","B"]},
        {transl:"short one",is_problematic:False,prevalence:1},
    ]}
If `is_problematic` is omitted, it is assumed to be `False`. If `prevalence` is omitted when multiple translations are available, any one of those can be chosen. In this example "translation" will be picked, because it has higher `prevalence`.
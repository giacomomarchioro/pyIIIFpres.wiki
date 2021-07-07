pyIIIFpres checks the language subtags of labels, summaries and other text content against the [language subtag registry](https://www.iana.org/assignments/language-subtag-registry/language-subtag-registry).

In this registry, there are more than 190 two-letters subtags and 8022 three-letters subtags, hence you have 28% chance that inserting a random two-letter string will result in a valid subtag and 45% chance that inserting a random three-letters string will result in a valid three-letter tag.

You might want to limit the check to a subset of languages you know are in your document to avoid these errors. This can be achieved by reassigning the `LANGUAGES` global variable:

```python
from IIIFpres import iiifpapi3,BCP47lang 
iiifpapi3.LANGUAGES = [BCP47lang.english,BCP47lang.spanish]
# all the rest of your script
```
[pyIIIFpres checks](https://github.com/giacomomarchioro/pyIIIFpres/blob/623eb788e90ca0d15b84906b088d16ac049cd34b/IIIFpres/iiifpapi3.py#L419) the format MIME type based on [IANA media types page](https://www.iana.org/assignments/media-types/media-types.xhtml), building the missing templates from the registry and the format for instance `image/jpeg`,`image/gif` etc. etc.

The full list of media types used by pyIIIFpres can be accessed using: 

```python
from IIIFpres import iiifpapi3
iiifpapi3.MEDIATYPES
```

An additional helper class gives you the possibility to access the mediatypes using the dot notation:

```python
from IIIFpres import MediaTypes                                         
```

```python
In [1]: MediaTypes.audio.mp4                                                    
Out[1]: 'audio/mp4'

In [2]: MediaTypes.image.jp2                                                   
Out[2]: 'image/jp2'

In [3]: MediaTypes.application.json_seq                                        
Out[3]: 'application/json-seq'
```

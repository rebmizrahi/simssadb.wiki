I was getting the following error:

``Exception Value: 'list' object has no attribute 'split'``

I fixed by changing this file: ``<yourpath>/site-packages/haystack/backends/solr_backend.py``

Changed
```python
app_label, model_name = raw_result[DJANGO_CT].split('.')
``` 
to
```python 
            if isinstance(raw_result[DJANGO_CT], list):
                app_label, model_name = raw_result[DJANGO_CT][0].split('.')
            else:
                app_label, model_name = raw_result[DJANGO_CT].split('.')
```

I was getting the following error:

```
File "<yourpath>/site-packages/django/db/models/fields/__init__.py", line 947, in get_prep_value
TypeError: int() argument must be a string, a bytes-like object or a number, not 'list'
```

I changed line 947 in the above file from
```python
 return int(value)
```

to

```python
 if isinstance(value, list):
     return int(value[0])
 return int(value)
```

This created another error:

```
File "<your path>/site-packages/haystack/query.py", line 181, in post_process_results
    result.pk = result_klass(result.pk)
TypeError: int() argument must be a string, a bytes-like object or a number, not 'list'
```

Which I fixed with by changing line 181 from

```python
 result.pk = result_klass(result.pk)
```

to

```python
 if isinstance(result.pk, list):
    result.pk = result_klass(result.pk[0])
 else:
   result.pk = result_klass(result.pk)
```

I posted a comment in the Haystack github issue for this problem and I'm waiting for a response to see if there is a better fix.
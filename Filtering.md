**Filtering**
* Brief:
  - Applying filter options to the entire database, without any search queries

* HTML:
  - list of checkboxes, one for each type in database
  - apply filters button that creates a url with the selected filters

* Django:
  - add url regex to urls.py
  - in new view, filter database and return list to a template that has for loop for the results

[AWS Documentation](http://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_GetItem.html)

## Available Methods:
* [consistent](All-Methods#consistent)
* [addNames](All-Methods#addNames)
* [addKey](All-Methods#addKey)
* [projection](All-Methods#projection)
* [consumed](All-Methods#consumed)
* [getResults](All-Methods#getResults)


```
// EXAMPLE:

  $db->GetItem('sampletable')
    ->consistent()
    ->addNames(array(
      '#C1'=>'col1',
      '#C2'=>'col2'
    ))
    ->addKey('keyname','keyvalue')
    ->projection(array(
      '#C1',
      '#C2'
    ))
    ->consumed('TOTAL')
    ->getResults();


```
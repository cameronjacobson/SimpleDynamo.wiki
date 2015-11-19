[AWS Documentation](http://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_DeleteItem.html)

## Available Methods:
* [conditional](All-Methods#conditional)
* [addNames](All-Methods#addNames)
* [addValues](All-Methods#addValues)
* [deleteKey](All-Methods#deleteKey)
* [consumed](All-Methods#consumed)
* [metrics](All-Methods#metrics)
* [setReturnValues](All-Methods#setReturnValues)
* [getResults](All-Methods#getResults)


```
// EXAMPLE:

$db->DeleteItem('sampletable')
  ->deleteKey('id','keyvalue')
  ->addNames(array(
    '#C1'=>'col1',
    '#C2'=>'col2'
  ))
  ->addValues(array(
    ':val1'=>11,
    ':val2'=>99
  ))
  ->conditional(function(){
    return $this->__and(array(
      '#C1 = :val1',
      '#C2 < :val2'
    ));
  })
  ->consumed('TOTAL')
  ->metrics('SIZE')
  ->setReturnValues('ALL_OLD')
  ->getResults()
);



```
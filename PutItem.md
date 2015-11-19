[AWS Documentation](http://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_PutItem.html)

## Available Methods:
* [conditions](All-Methods#conditions)
* [addNames](All-Methods#addNames)
* [addValues](All-Methods#addValues)
* [addItem](All-Methods#addItem)
* [consumed](All-Methods#consumed)
* [metrics](All-Methods#metrics)
* [setReturnValues](All-Methods#setReturnValues)
* [getResults](All-Methods#getResults)

```
// EXAMPLE:

  $db->PutItem('sampletable')
    ->addNames(array(
      '#C1'=>'col1',
      '#C2'=>'col2'
    ))
    ->addValues(array(
      ':val1'=>1,
      ':val2'=>3,
    ))
    ->conditions(function(){
      return $this->__and(array(
        '#C1 = :val1',
        '#C2 = :val2'
      ));
    })
    ->addItem(array(
      'id'=>'abc',
      'a'=>'4',
      'c'=>'5'
    ))
    ->consumed('TOTAL')
    ->metrics('SIZE')
    ->setReturnValues('ALL_OLD')
    ->getResults();


```
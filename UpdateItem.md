[AWS Documentation](http://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_UpdateItem.html)

## Available Methods:
* [conditions](All-Methods#conditions)
* [addNames](All-Methods#addNames)
* [addValues](All-Methods#addValues)
* [updateKey](All-Methods#updateKey)
* [consumed](All-Methods#consumed)
* [metrics](All-Methods#metrics)
* [setReturnValues](All-Methods#setReturnValues)
* [updates](All-Methods#updates)
* [getResults](All-Methods#getResults)

```
// EXAMPLE:

$db->UpdateItem('sampletable')
  ->updateKey(array(
    'id1'=>42,
    'id2'=>'abc'
  ))
  ->addNames(array(
    '#C1'=>'col1',
    '#C2'=>'col2'
  ))
  ->addValues(array(
    ':val1'=>'1',
    ':val2'=>'2'
  ))
  ->conditions(function(){
    return $this->__and(
      '#A = :val1',
      '#B = :val2'
    );
  })
  ->updates(function(){
    $this->_add_(array(

    ));
    $this->_set_(array(

    ));
  })
  ->setReturnValues('ALL_OLD')
  ->consumed('TOTAL')
  ->metrics('SIZE')
  ->getResults();


```
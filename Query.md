[AWS Documentation](http://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_Query.html)

## Available Methods:
* [consistent](All-Methods#consistent)
* [startKey](All-Methods#startKey)
* [addNames](All-Methods#addNames)
* [addValues](All-Methods#addValues)
* [limit](All-Methods#limit)
* [projection](All-Methods#projection)
* [consumed](All-Methods#consumed)
* [desc](All-Methods#desc)
* [specific | projected | count | all](All-Methods#specific) (maps to options in "Select" attribute)
* [expressions](All-Methods#expressions)
* [conditions](All-Methods#conditions)
* [setIndex](All-Methods#setIndex)
* [getResults](All-Methods#getResults)


```
// EXAMPLE:

  $db->Query('tablename')
    ->consistent()
    ->addNames(array(
      '#C1'=>'col1',
      '#C2'=>'col2',
      '#ID1'=>'id1',
      '#ID2'=>'id2'
    ))
    ->addValues(array(
      ':val1'=>1,
      ':val2'=>3,
      ':val3'=>42,
      ':val4'=>array("msg"=>"this is a test")
    ))
    ->expressions(function(){
      return $this->__and(array(
        '#A = :val1',
        '#B < :val2',
      ));
    })
    ->startKey(array(
      'id1'=>42,
      'id2'=>"this is a test"
    ))
    ->setIndex('id1')
    ->conditions(function(){
      return $this->__and(array(
        '#ID1 = :val3',
        '#ID2 = :val4'
      ));
    })
    ->limit(1)
    ->projection(array(
        'col1','col2',
    ))
    ->consumed('TOTAL')
    ->desc()
    ->specific() // OR ->projected OR ->count OR ->all()
    ->getResults();


```
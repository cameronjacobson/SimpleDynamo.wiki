[AWS Documentation](http://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_Scan.html)

## Available Methods:
* [consistent](All-Methods#consistent)
* [addNames](All-Methods#addNames)
* [addValues](All-Methods#addValues)
* [startKey](All-Methods#startKey)
* [limit](All-Methods#limit)
* [projection](All-Methods#projection)
* [setIndex](All-Methods#setIndex)
* [consumed](All-Methods#consumed)
* [segment](All-Methods#segment)
* [specific | projected | all | count](All-Methods#specific)
* [filters](All-Methods#filters)
* [getResults](All-Methods#getResults)

```
// EXAMPLE:

  $db->Scan('mytabletest')
    ->consistent()
    ->addNames(array(
      '#C1'=>'col1',
      '#C2'=>'col2'
    ))
    ->addValues(array(
      ':val1'=>1,
      ':val2'=>3
    ))
    ->startKey(array('id1'=>41,'id2'=>'aaa'))
    ->setIndex('id1')
    ->filters(function(){
      return $this->__and(array(
        '#C1 = :val1',
        '#C2 < :val2'
      ));
    })
    ->limit(1)
    ->projection(array(
        'a','c',
    ))
    ->consumed('TOTAL')
    ->desc()
    ->specific() // OR projected() OR all() OR ->count
    ->segment(1,2)
    ->getResults();


```
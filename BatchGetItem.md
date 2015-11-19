[AWS Documentation](http://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_BatchGetItem.html)

## Available Methods:
* [table](All-Methods#table)
* [consistent](All-Methods#consistent)
* [addNames](All-Methods#addNames)
* [addKeys](All-Methods#addKeys)
* [projection](All-Methods#projection)
* [getResults](All-Methods#getResults)

```
// EXAMPLE: 

$db->BatchGetItem()

  //separated for emphasis
  ->table('sampletable')
  ->consistent()
  ->addNames(array(
    '#C1'=>'col1',
    '#C2'=>'col2',
  ))
  ->addKeys('id',array(
    'keyname'
  ))
  ->projection('#C1, #C2')

  //separated for emphasis
  ->table('anothertable')
  ->consistent()
  ->addNames(array(
    '#C1'=>'col1',
    '#C2'=>'col2',
    '#C3'=>'col3',
  ))
  ->addKeys('id',array(
    'keyname'
  ))
  ->projection('#C1, #C2, #C3')
  ->getResults()
```
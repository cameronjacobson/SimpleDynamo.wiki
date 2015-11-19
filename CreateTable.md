[AWS Documentation](http://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_CreateTable.html)

## Available Methods:
* [addAttributes](All-Methods#addAttributes)
* [addGlobal](All-Methods#addGlobal)
* [addSchema](All-Methods#addSchema)
* [addLocal](All-Methods#addLocal)
* [throughput](All-Methods#throughput)
* [stream](All-Methods#stream)
* [getResults](All-Methods#getResults)

```
// EXAMPLE:

$db->CreateTable('sampletable')
  ->addAttributes(array(
     'id1'=>'N',
     'id2'=>'S',
     'global0'=>'N',
     'global1'=>'N',
     'local1'=>'N',
     'local2'=>'N'
  ))
  ->addGlobal('globalindex',function(){
    $this->addKeys(array(
      'global0'=>'HASH',
      'global1'=>'RANGE'
    ));
    $this->projection(array(
      'col1',
      'col2'
    ));
    $this->throughput(1,1);
  })
  ->addSchema(array(
    'id1'=>'HASH',
    'id2'=>'RANGE'
  ))
  ->addLocal('localindex',function(){
    $this->addKeys(array(
      'id1'=>'HASH',
      'local1'=>'RANGE'
    ));
    $this->projection('ALL');
  })
  ->addLocal('localindex2',function(){
    $this->addKeys(array(
      'id1'=>'HASH',
      'local2'=>'RANGE'
    ));
    $this->projection('KEYS_ONLY');
  })
  ->throughput(1,1)
  ->stream('NEW_AND_OLD_IMAGES')
  ->getResults()
);


```
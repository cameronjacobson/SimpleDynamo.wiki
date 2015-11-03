# Getting Started

When I first started working on this project the objectives were simple. (1) Reduce verbosity of the AWS PHP SDK version of DynamoDB interface without losing access to any core features of the interface (2) Make sure the new version of the interface is composable.

I hope it's obvious, when you look at the `examples/*.php` that I've achieved objective #1.  Objective #2 is accomplished by making [method chaining](https://en.wikipedia.org/wiki/Method_chaining) a central feature of the project.

For the 13 main "actions" that you can call, you chain all methods together, building up the structure of your call to AWS.  Finally, in all 13 actions, you will call the "getResults()" method in order to make the call to the AWS infrastructure.

## List of Actions:
* [BatchGetItem](BatchGetItem)
* [BatchWriteItem](BatchWriteItem)
* [CreateTable](CreateTable)
* [DeleteItem](DeleteItem)
* [DeleteTable](DeleteTable)
* [DescribeTable](DescribeTable)
* [GetItem](GetItem)
* [ListTables](ListTables)
* [PutItem](PutItem)
* [Query](Query)
* [Scan](Scan)
* [UpdateItem](UpdateItem)
* [UpdateTable](UpdateTable)

## List of Methods:
* [addAttributes](All-Methods#addAttributes)
* [addGlobal](All-Methods#addGlobal)
* [addItem](All-Methods#addItem)
* [addKey](All-Methods#addKey)
* [addKeys](All-Methods#addKeys)
* [addLocal](All-Methods#addLocal)
* [addNames](All-Methods#addNames)
* [addSchema](All-Methods#addSchema)
* [addValues](All-Methods#addValues)
* [conditions](All-Methods#conditions)
* [conditional](All-Methods#conditional)
* [consistent](All-Methods#consistent)
* [consumed](All-Methods#consumed)
* [desc](All-Methods#desc)
* [expressions](All-Methods#expressions)
* [filters](All-Methods#filters)
* [getResults](All-Methods#getResults)
* [limit](All-Methods#limit)
* [metrics](All-Methods#metrics)
* [multiDelete](All-Methods#multiDelete)
* [multiPut](All-Methods#multiPut)
* [projection](All-Methods#projection)
* [segment](All-Methods#segment)
* [setIndex](All-Methods#setIndex)
* [setReturnValues](All-Methods#setReturnValues)
* [specific | projected | count | all](All-Methods#specific)
* [startKey](All-Methods#startKey)
* [stream](All-Methods#stream)
* [table](All-Methods#table)
* [throughput](All-Methods#throughput)
* [updates](All-Methods#updates)


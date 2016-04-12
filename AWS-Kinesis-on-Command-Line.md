## Installing AWS CLI

```
pip3 install --upgrade awscli
```

## Configuring AWS CLI

```
~/ ᐅ aws configure
AWS Access Key ID [****************KBYQ]:
AWS Secret Access Key [****************umyc]:
Default region name [us-east-1]:
Default output format [None]:
```

## Creating a Stream

Creating a stream is simple and results in no output on success.
```

~/ ᐅ aws kinesis create-stream --stream-name kaeawc --shard-count 1
```

If performed again on the same name a conflict will occur:
```
~/ ᐅ aws kinesis create-stream --stream-name kaeawc --shard-count 1

A client error (ResourceInUseException) occurred when calling the CreateStream operation: Stream kaeawc under account 605210442326 already exists.
```

## Listing Current Streams

```
~/ ᐅ aws kinesis list-streams
{
    "StreamNames": [
        "aj-test-stream",
        "kaeawc",
        "match",
        "match-dev",
        "mj-dev-stream",
        "rating",
        "rating-dev",
        "user-events-dev",
        "user-events-prod"
    ]
}
```

## Getting Shard Iterator


```
~/ ᐅ aws kinesis get-shard-iterator --stream-name kaeawc --shard-id shardId-000000000000 --shard-iterator-type LATEST
{
    "ShardIterator": "AAAAAAAAAAH0sAI+keNHyqI/xcFUxFtXChGxzfwNv7K2k+x0HP9kVShV/FOyR4v0Rd2ZGjDyEEw0pwLnuTyIQrJzZtHxZE8WJUi/PLw39Ix4A1hwEt1Zld+DwxgrLjuVNuIhVopjBGNnAwX4t43Uz/EL4xZpvc5w5OAO8xD7ZDzMMPDZEpXnVEmOCNEu67UC7bQ3O3qR15IiCk+XqCyWOSnNS8AiUfpU"
}
```

## Creating New Record

Putting a single record into the stream requires some data, a stream name, and a partition key. The partition key is used to map records to different shards in the stream, limited to 256 characters with an MD5 hash performed to map to 128 bit integer values.

```
~/ ᐅ aws kinesis put-record --stream-name kaeawc --data hi --partition-key a
{
    "ShardId": "shardId-000000000000",
    "SequenceNumber": "49560972397812997327035228570109106468073255557891358722"
}
```

## Reading Records

The reason we obtained the shard iterator previously was so we could start reading from that point in stream history. Note that we don't specify the shard or stream name, which means a consumer only needs to keep running this operation to keep getting new data even when shard scaling operations occur.

```
~/ ᐅ aws kinesis get-records --shard-iterator AAAAAAAAAAH0sAI+keNHyqI/xcFUxFtXChGxzfwNv7K2k+x0HP9kVShV/FOyR4v0Rd2ZGjDyEEw0pwLnuTyIQrJzZtHxZE8WJUi/PLw39Ix4A1hwEt1Zld+DwxgrLjuVNuIhVopjBGNnAwX4t43Uz/EL4xZpvc5w5OAO8xD7ZDzMMPDZEpXnVEmOCNEu67UC7bQ3O3qR15IiCk+XqCyWOSnNS8AiUfpU
{
    "Records": [
        {
            "PartitionKey": "a",
            "Data": "aGk=",
            "SequenceNumber": "49560972397812997327035228570109106468073255557891358722",
            "ApproximateArrivalTimestamp": 1460476731.723
        }
    ],
    "NextShardIterator": "AAAAAAAAAAG75rOy+hXwJkga6kgGnOvwfedbQdHXhpOE2avnRROZ8i0zRGekJahTGL3EjQfK4AkzVRtPDPwolHAAMwIgGBgBc9h1M2WHRHi4FI4gcbon4AFcGLiI98FEL36PZ7cZzVzz59qqOEagoLRDMKgujAj/AwemwEfIxSPh85xDFY5+51qmePWC7KszhRADwNXuNka6+AYG/j7dFFV7+5xOM+aw",
    "MillisBehindLatest": 0
}
```

In order to keep consuming data from the stream we use the `NextShardIterator` on subsequent requests.

```
~/ ᐅ aws kinesis get-records --shard-iterator AAAAAAAAAAG75rOy+hXwJkga6kgGnOvwfedbQdHXhpOE2avnRROZ8i0zRGekJahTGL3EjQfK4AkzVRtPDPwolHAAMwIgGBgBc9h1M2WHRHi4FI4gcbon4AFcGLiI98FEL36PZ7cZzVzz59qqOEagoLRDMKgujAj/AwemwEfIxSPh85xDFY5+51qmePWC7KszhRADwNXuNka6+AYG/j7dFFV7+5xOM+aw
{
    "MillisBehindLatest": 0,
    "Records": [],
    "NextShardIterator": "AAAAAAAAAAHedS6dcTE+04HHIEBNK9kmocbvxt81lOFBfMnBTq9DhBhQSsvA48eZvS7mfqGDwkTfxTX3ENwvF/Gi1cfNpne3GUKo49foH0o+q0zANIXkIuOEuoeT43IwUAM0VzYXe8ewxZiszJFVOGXBOqeyq2Z2V/Gcfm1Bl0Pl++VaKdihCUB7KuAf7IYVPMlVSKkwzMu79SxVUYaMYREWmBxB7q3L"
}
```
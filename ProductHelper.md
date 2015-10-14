This helper helps users fetching the product information from Amazon. To use this helper in controller, `include ProductHelper` first.

Inside this helper, there is a class `AmazonProductQuery`. The class has several methods:
* `initialize(associate_tag)`
* `set_credential(id, key)`
* `generate_url`
* `search(keywords)`

Simple usage:

1. Obtain an [AWS credential](http://docs.aws.amazon.com/general/latest/gr/aws-security-credentials.html) first. The credential should contain `associate_tag`, `access_id`, and `secret_key`.
2. New a instance.
`query = AmazonProductQuery(associate_tag)`
3. Setup credential.
`query.set_credential(access_id, secret_key)`
4. Search by keywords.
`items = query.search(keywords)`

The search result is a list of product class `AmazonProduct`. It contains
* `asin` ASIN 
* `title` product title
* `image` list of image urls
* `price` current lowest price
* `url` detail url
Sirius tries to provide very natural querying interface. There are three types are queries, mimicking three different types of REST interface provided by the horizon.

#### Point queries: 
Point queries are requests to fetch details about a resource, e.g. account, ledger, transaction etc.
```python
>>> # to fetch account details given account-id
>>> stellar.account('GDKGNWAE7N2KH6MLY5GGZUZWK775TH2M7YFIYEYRXDEGZ2OEATD3QKB4').fetch()
Account(id=GDKG__QKB4,seq=28551568194273309,balances=[Balance(9521.0139279 XLM)])
>>> # to fetch ledger details given ledger-id
>>> stellar.ledger('187345').fetch()
Ledger(id=1020__ce16,ledseq=187345)
```

#### Paginated queries:
Queries which return multiple rows are paginated queries. Either you can fetch all the resources of given type or you can fetch all resources in context of other resource. e.g. you can fetch all transactions on stellar network or fetch all transactions for given account or ledger.

```python
>>> #fetch all stellar transactions
>>> stellar.transactions().fetch()
<stellar.api.Page object at 0x106d57ad0>
>>> #fetch effects of account 
>>> stellar.account('GDKGNWAE7N2KH6MLY5GGZUZWK775TH2M7YFIYEYRXDEGZ2OEATD3QKB4').effects().fetch()
<stellar.api.Page object at 0x10658d410>
>>> #fetch date of first transaction of given account
>>> stellar.account('GDKGNWAE7N2KH6MLY5GGZUZWK775TH2M7YFIYEYRXDEGZ2OEATD3QKB4').transactions().first().created_at
datetime.datetime(2018, 1, 13, 15, 27, 35)
```

Every paginated query (optionally) accepts three parameter.
1. Cursor - If you want to start querying from particular resource then you can specify page_token of that resource as cursor. Every resource (e.g. account, operation, ledger) has page_token property set when you retrieve it using sirius API.
2. limit - number of resources to be returned in single query. By default, 10 items will be requested.
3. order - By default, API returns result in order of their creation time, in ascending order ('asc', Earlier created resources first). Resource can be requested in descending order by specifyig order='desc'. 

```python
>>> #fetch latest 5 ledgers 
>>> stellar.ledgers().fetch(limit=5, order='desc')
<stellar.api.Page object at 0x106d57ad0>
>>> o = stellar.account('GDKGNWAE7N2KH6MLY5GGZUZWK775TH2M7YFIYEYRXDEGZ2OEATD3QKB4').operations().first()
>>> #fetch 5 operations since specified account's first operation
>>> stellar.operations().fetch(cursor=o.paging_token, limit=5)
<stellar.api.Page object at 0x1067cc6d0>
```

All API, which supports paging, returns page object which has entries from current page and also can be used to request further pages.
```python
# print latest 5 transactions and fee involved in those transactions
def print_trx_fee():
    p = stellar.transactions().fetch(limit=5, order='desc')
    for t in p.entries():
        print('Trx(%s) = %s' % (t.trxid, t.fee_paid))
        
#request latest transactions and print until sum of their fee
#exceed input amount
def print_trx_until_fee(fee):
    feesum = 0
    p = stellar.transactions().fetch(order='desc')
    #when there is no more next/prev page, p.entries() returns empty list
    while len(p.entries()) > 0:
        for t in p.entries():
            print('Trx(%s) = %s' % (t.trxid, t.fee_paid))
            feesum += t.fee_paid
            if feesum > fee:
                return
        #request new page
        p = p.next()
```

#### Streaming queries:
Some of the stellar horizon API supports streaming. Sirius API, in this case, will return generator iterator that will block until next records are available. This generator iterator can be used in python for-loop to get next records for processing:

```python
#get last transactions and start streaming from that transaction onwards
l = stellar.transactions().last()
for r in stellar.transactions().stream(cursor=l.paging_token):
    print(r.trxid)
```
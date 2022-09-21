Different exchanges give different descriptions for this error, some examples:
```
Binance: 'Timestamp for this request is outside of the recvWindow'

Bybit:
ret_code: 10002,
ret_msg: 'invalid request, please check your timestamp and recv_window param
```

## Explanation
The auth/signature mechanism works using a time window. You’re saying you signed the request at this timestamp. The server will reject the request if it arrives later than “timestamp + recvWindow”, to prevent replay attacks. The recv window allows you to tell the API server how much of a delay you're willing to accept.

If your machine time is out of sync or your network is struggling, you may need more time than the default recv window, but usually it’s better to treat the root cause (sync machine time via something like ntp or fix your internet) than to just keep bumping the recv window to a higher value.

## Actions

Check your system time. 

If in unix, sync it with something like ntp. Windows, something like atomic clock. 

If you’re more than 5 seconds on the wrong time, it’ll break authenticated requests due to the default recv window. You can change the recv window in most connectors, but the real solution is to fix your time first.

I also made this if you want to experiment with your system time vs latency vs server time on bybit spot apis: https://github.com/tiagosiebler/awesome-crypto-examples/blob/master/src/exchanges/bybit/time/log-latency-spot.ts
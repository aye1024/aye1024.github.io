---
layout: post
title:  "Published my first website!"
date:   2026-11-28 20:10:07 -0500
categories: coding stuffs
---
Probably should have published this website much earlier, but better late than never. Testing some markdown + ruby stuff below. 

Here's some **bold text**.

Here's one of my favorite commands: `docker-compose up -d`.

Here's a code snippet:

{% highlight ruby %}
def class Solution:
  maxProfit(self, prices: List[int]) -> int:
  left = 0
  right = 1
  max_profit = 0
  while right < len(prices):
    profit = prices[right] - prices[left]
    if profit < 0:
      left = right
      right += 1
    else:
      if profit > max_profit:
      max_profit = profit
      right += 1
  return max_profit
#this is my initial solution to 121. Best Time to Buy and Sell Stock
{% endhighlight %}

Finally, here's a link to an [awesome video][awesome-video]!

[awesome-video]: https://www.youtube.com/watch?v=dQw4w9WgXcQ

;What is AlphaSmithy?
:AlphaSmithy lets you run backtest without having to write code (because we do that for you).
;It is a weird name...
:Well, we thought we all can forge our "alpha", all we need is a little "smithy"...
;Who are you?
:We are two programmers that also like investing. 
;What made you want to build this?
:Quantative analysis, also known as simply quant, is quite popular in Wall Street. But this is inaccessible to an average investor because of both the lack of historical data and the need to write code. So we thought, maybe we can help by getting the data and removing the need for coding. 
;What is a backtest?
:First one forms a strategy based on quantative data, and then using historical stock data (price, quarterly reports etc...), one tests that strategy. 
:E.g. 
:You think stocks with lowest price to book ratio will do better over the long run, so your strategy might be holding 25 stocks with the lowest price to book ratio each month with equal weighting. You also think that it is important to hold large, more established companies, so you will limit the choice by first filtering the universe of stocks to only include ones that have market cap over 1 billion. You also want to avoid companies that have too much debt, so you will further filter out stocks of companies that have long-term debt to equity ratio of more than 50%. 
;Why do I want to run a backtest?
:By utilizing historical stock data, you can determine whether your strategy outperforms the SP500. The alternative would be start a simulation now and wait many years to observe the result, kind of a drag...
;Exactly how does it work?
:Let's say you selected the following options to form your strategy:
:#Gross profit margin greater than 30%.
:#Sort by market cap, largest first. 
:#Monthly rebalance (rebalance at the start of each month).
:#Hold 25 stocks. 
:#Period between Jan 1 2002 and May 1 2017.
:We start the simulation on Jan 1 2002. Before trading starts, from all U.S. traded stocks, we remove any stocks that don't satisfy the condition "gross profit margin greater than 30%" based on a trailing twelve month basis. From what is left over, we then sort them descendingly (since we want the largest first) by market capitalization based on the previous close. We keep the top 25. We place market orders buy for each of the 25 stocks, allocating 1/25 of the capital to each. We do not trade for the rest of the month. 
:On Feb 1, we again chose 25 stocks using the same criteria. If we hold any stocks that are no longer in this selection, we place market order to sell them. We then buy and sell shares so we can end up with each stock taking 1/25 of the total capital. We again hold them throughout the month. 
:We repeat this until May 1 2017. 
;What assumptions do you make?
:#Starting capital: 10,000 dollars. 
:#Transaction price is the closing price on the day trade is placed. 
:#Trades are limited to 2.5% of daily volume for any stock. 
:#Any orders that are not filled in a day because of the 2.5% limit is cancelled by the end up the day. We place new orders on the next trading day, aiming for the same percentage weight. 
;Why closing price instead of real-time / minute level price? 
:We have not obtained minute-level price information as it is very expensive. Also we don't yet have enough compute power to run the simulation in minute-level resolution. 
;Why do you decide to use 2.5% of the daily trading volume?
:It's just a reasonable small number. The thinking is that you can trade 2.5% of the daily volume in real life and not have a significant effect on the stock price. 
;I don't understand the metrics!
:You can click on "metrics" for a popup that links investopedia that has good explanations for each one. 
;Why don't you have technical indicators?
:We have not yet figured out how to efficiently do moving averages etc... Also we are value investors at heart so we naturally started with fundamental data. But it is definitely in the plan to include technical data!
;Any future plans?
:As I have mentioned, we will include technical data. We also will add more fundamental data. However we will need to figure out a way to present them effectively so you don't get overwhelmed as a user. We may at some point include minute-level price and enable minute-level simulation. 
;How can I help?
:You can send ideas to us using email to fundecktrack at gmail.com. You can spread the word for us and let your friends know about AlphaSmithy. And you can buy us a beer by clicking the donate button!
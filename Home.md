Welcome to the hudson v.2 wiki!

### Introduction

### Enhancement
- Chronological backtesting
    - Problem: v.1 runs asset by asset, so it sometimes travels back in time (weak form of look-ahead bias)
    - Prevents look-ahead bias
    - Throws an exception when the requested execution's date is not latest; app/AATrader example no longer works as is
- EODBalanceSet class
    - Problem: v.1 only considers the return of each position from the entering & exit prices, so it can place unlimited amount of orders (= infinite capital)
    - Introduces brokerage account concept to track the account balance in dollars
    - Initializes initial capital, and consequently updates the cash balance and the value of open positions every day
    - Throws an exception when the balance goes to negative after the requested execution
    - Enables to calculate more interesting statistics such as beta and alpha

### hudson v.1 Debug
- lib/Price.cpp : error in switch statement 
```cpp
Price Price::last( const std::string& symbol, Series::EODDB::PriceType pt ) throw(PriceException)
{
    if( Series::EODDB::instance().get(symbol).empty() )
        throw PriceException("Empty series database");
    
    Series::DayPrice item = Series::EODDB::instance().get(symbol).last();
    
    double priceval = 0;
    switch ( pt ) {
            
        case EODDB::OPEN:
            priceval = item.open;
            break;  // <-- this line was omitted causing PriceException when last() is called
            
        case EODDB::CLOSE:
            priceval = item.close;
            break;  // <-- this line was omitted causing PriceException when last() is called
            
        case EODDB::ADJCLOSE:
            priceval = item.adjclose;
            break;  // <-- this line was omitted causing PriceException when last() is called
            
        default:
            throw PriceException("Invalid price type");
    }
    
    return Price(priceval);
}
```

- next 
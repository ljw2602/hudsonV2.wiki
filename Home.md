Welcome to the hudson v.2 wiki!

### Introduction

### Enhancement
- Transaction class
    - Introduced Transaction class to track the history of entire executions
    - Throws an exception when the requested execution's date is not latest; app/AATrader example no longer works
- Bankroll class
    - Introduced Bankroll class to track the account balance
    - Initialize capital once, and consequently update the balance after each execution
    - Throws an exception when the balance goes to negative after the requested execution
- next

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
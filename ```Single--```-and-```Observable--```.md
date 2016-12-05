RxRapidApi supports both ```Single<>``` and ```Observable<>``` as return types from interface methods.  

The ```Single<>``` return type tends to be used for one-shot API calls, where you only needs to worry about ```onSuccess()``` and ```onError()``` - see http://reactivex.io/documentation/single.html
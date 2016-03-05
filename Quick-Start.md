## Quick Start
```java
DadaInMemoryConfigStorage configStorage = new DadaInMemoryConfigStorage();
configStorage.setAppKey("..."); 

DadaService dadaService = new DadaServiceImpl();
dadaService.setDadaConfigStorage(configStorage);

dadaService.getCancelReasons()
dadaService.testGetCities()

DadaAddOrderReq req = new DadaAddOrderReq();
...
// set DadaAddOrderReq
...
DadaAddOrderResp addOrderResp = dadaService.addOrder(req);

```

## Order Callback
```java

DadaInMemoryConfigStorage configStorage = new DadaInMemoryConfigStorage();
configStorage.setAppKey("..."); 

DadaService dadaService = new DadaServiceImpl();
... create dadaCallbackHandler
dadaService.setDadaCallbackHandler(dadaCallbackHandler);
... url params parse to callbackMessage 
dadaService.orderCallback(callbackMessage)
```
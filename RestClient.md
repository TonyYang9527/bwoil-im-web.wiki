## RestClient
EndPointConfig

```
public interface EndPointConfig {
	public static final EndPoint getAllCities = new EndPoint (RestMethod.GET, "/cities")
    public static final EndPoint getAllCitiesByPagination = new EndPoint (RestMethod.POST, "/cities")
	public static final EndPoint getCityById = new EndPoint (RestMethod.GET, "/cities/{id}")
	public static final EndPoint updateCityById = new EndPoint (RestMethod.PUT, "/cities/{id}")
	public static final EndPoint createCity = new EndPoint (RestMethod.POST, "/cities/create")
	public static final EndPoint createCity = new EndPoint (RestMethod.DELETE, "/cities/{id}")
    public static final EndPoint externalEndpoint = new EndPoint (RestMethod.GET, "http://google.com")
}
```


call internal api
```
Param uriParam = new Param("id","1")
City city = new City ();			  
RestClient.call(EndPointConfig.updateCityById, uriParam, city)
```
call external api
```
Map<String, Object> queryString = ImmutableMap.<String, Object> builder()
			      .put("name", "Singapore")
			      .build();
RestClient.externalCall(externalEndpoint,null, queryString, null)
```
call pagination
```
PaginationRequest
    -- int start: starting record
    -- int pageSize: no of records per page
    -- T condition:  
PaginationRequest request = new PaginationRequest(1,2,null);
RestClient.call(EndPointConfig.getAllCitiesByPagination, null, request)
```

Response 
```
RestClient.call(EndPointConfig.updateCityById, uriParam, city).json()
RestClient.call(EndPointConfig.updateCityById, uriParam, city).toString()
RestClient.call(EndPointConfig.updateCityById, uriParam, city).obj(City.class)
RestClient.call(EndPointConfig.updateCityById, uriParam, city).get("data").obj(City[].class)
```
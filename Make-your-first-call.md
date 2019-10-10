In the following call, we show you an example of how to use Popnable API Library. 

1. Require Autoload Files 
2. Replace `$api_key` with your own [API Key](Get-API-Keys). 
3. Invoke Popnable API Client Wrapper to initialize your key `new \Popnable\Client($api_key)`
4. Create an instance to the command that you would like to fetch data. In this example, we request Songs API. As a parameter put the initialization variable `new \Popnable\Commands\Songs($client);`.
5. As the final step, call the method of the API that you would like. Here we call `getSongs()` with required parameters described in [Songs API](songs-api).
6. Handle the received json [response](response) as you need.

 > <?php
    require_once __DIR__ . '/vendor/autoload.php'; // Autoload files using Composer autoload

    $api_key = 'YOUR-API-KEY';

    $client = new \Popnable\Client($api_key);

    $popnable = new \Popnable\Commands\Songs($client);
    $response = $popnable->getSongs([
           'ids' => '2,6,12'
    ])



If you need to get particular partition of the response, you can write the following:

* $response->getStatus(); - parse text representation of the occurred errors (if any) 
* $response->getStatusCode(); - parse HTTP response code
* $response->getErrors(); - parse numberic representation of the occurred errors (if any) 
* $response->getArray(); - parse the result of the response to array
* $response->getUnits(); - parse current information about the units
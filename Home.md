To use the below code make sure you create a fresh laravel 5 app and install the "l5ebtapi" package, use Laravel's vendor:publish to copy a default config file to "config/l5ebtapi.php" then edit the config file and save your eBay developer app credentials before using this code. You must also get a user token as well. See notes in the controller class constructor below.

I have created a Laravel controller class to demonstrate a simple example of each method in the "l5ebtapi" package. Simply copy the Routes and place them into "routes.php" in a new laravel 5 app.

`// L5ebtapi example routes

Route::get('/ebayOfficialTime', 'Examples\ExamplesController@ebayOfficialTime');

Route::get('/ebaySessionId', 'Examples\ExamplesController@ebaySessionId');

Route::get('/ebayToken', 'Examples\ExamplesController@ebayToken');

Route::get('/ebayDetails', 'Examples\ExamplesController@ebayDetails');

Route::get('/ebayCategories', 'Examples\ExamplesController@ebayCategories');

Route::get('/ebayCategoryFeatures', 'Examples\ExamplesController@ebayCategoryFeatures');

Route::get('/ebayCategorySpecifics', 'Examples\ExamplesController@ebayCategorySpecifics');

Route::get('/ebayItem', 'Examples\ExamplesController@ebayItem');

Route::get('/upSiteHostedPictures', 'Examples\ExamplesController@upSiteHostedPictures');

Route::get('/addFixedPriceItemFlatRate', 'Examples\ExamplesController@addFixedPriceItemFlatRate');`


Then create a new controller named "ExamplesController.php" in app/Http/Controllers/Examples and copy/paste the below controller class into it.

`<?php`

`// Remember the log file is your friend if you have any issues. (storage/logs/laravel.log)`

`// Place this controller into App/Http/Controllers/Examples`

`namespace App\Http\Controllers\Examples;`

`use App\Http\Controllers\Controller;`

`use rodshaffer\l5ebtapi\L5ebtapi;`

`//Required to retrieve the image for uploadSiteHostedPictures`

`use Illuminate\Support\Facades\Storage;`

`class ExamplesController extends Controller`

`{`

    `private $trading_service;`

    `/**`
     `* Create a new controller instance.`
     `*`
     `* @return void`
     `*/`
    `public function __construct()`
    `{`
        `// If you choose to "Get a Token from eBay via Your Application" you must configure your eBay signin settings`
        `// properly in your eBay developer account and you must also handle the http response properly as well OR you`
        `// can choose the "Get a User Token Here" link to retrieve a token quickly for testing purposes.`
        `$this->trading_service = new L5ebtapi(`
            `[`
                `'token' => 'The eBay auth token retrieved by first calling getSessionId() then using the SessionID' .`
                    `'to make a call to fetchToken() OR the token can be retrieved through your eBay developer account.'`
            `]`
        `);`

    `}`

    `/**`
     `* Get the eBay official time.`
     `*/`
    `public function ebayOfficialTime()`
    `{`

        `$response = $this->trading_service->getEbayOfficialTime(NULL);`

        `echo '<pre>';`
        `print_r($response);`
        `echo '</pre>';`

    `}// END - function getEbayOfficialTime()`

    `/**`
     `* Get an eBay session id.`
     `*/`
    `public function ebaySessionId()`
    `{`

        `$response = $this->trading_service->getSessionId(NULL);`

        `echo '<pre>';`
        `print_r($response);`
        `echo '</pre>';`

    `}// END - function ebaySessionId()`

    `/**`
     `* Fetch an eBay token. Must first make a successfull call to ebaySessionId() and supply the SessionID retrieved.`
     `*/`
    `public function ebayToken()`
    `{`

        `$response = $this->trading_service->fetchToken(['SessionID' => 'The SessionID retrieved from getSession()']);`

        `echo '<pre>';`
        `print_r($response);`
        `echo '</pre>';`

    `}// END - function ebayToken()`

    `/**`
     `* Get eBay details.`
     `*/`
    `public function ebayDetails()`
    `{`

        `$response = $this->trading_service->getEbayDetails(`
            `[`
                `'DetailName' => ['DispatchTimeMaxDetails']`
            `]`
        `);`

        `echo '<pre>';`
        `print_r($response);`
        `echo '</pre>';`

    `}// END - function ebayDetails()`

    `/**`
     `* Get eBay details.`
     `*/`
    `public function ebayCategories()`
    `{`

        `$response = $this->trading_service->getCategories([`

            `'DetailLevel' => [`

                `'ReturnAll'`

            `],`

            `'ViewAllNodes' => 'true'`

        `]);`

        `echo '<pre>';`
        `print_r($response);`
        `echo '</pre>';`

    `}// END - function ebayCategories()`

    `/**`
     `* Get eBay category features.`
     `*/`
    `public function ebayCategoryFeatures()`
    `{`

        `$response = $this->trading_service->getCategoryFeatures([`
            `'AllFeaturesForCategory' => 'true',`
            `'CategoryID' => '888',`
            `'FeatureID' => [`

                `'BestOfferEnabled',`
                `'VariationsEnabled'`

            `],`
            `'LevelLimit' => '2',`
            `'ViewAllNodes' => 'true',`
            `'DetailLevel' => [`

                `'ReturnAll',`
                `'ReturnMessages'`

            `]`
        `]);`

        `echo '<pre>';`
        `print_r($response);`
        `echo '</pre>';`

    `}// END - function ebayCategoryFeatures()`

    `/**`
     `* Get eBay category specifics.`
     `*/`
    `public function ebayCategorySpecifics()`
    `{`

        `$response = $this->trading_service->getCategorySpecifics([`
            `'CategoryID' => ['888', '11700'],`
            `'CategorySpecificsFileInfo' => 'false',`
            `'ExcludeRelationships' => 'false',`
            `'IncludeConfidence' => 'false',`
            `'MaxNames' => '10',`
            `'MaxValuesPerName' => '20',`
            `'Name' => 'Brand'`

        `]);`

        `echo '<pre>';`
        `print_r($response);`
        `echo '</pre>';`

    `}// END - function ebayCategorySpecifics()`

    `/**`
     `* Get an eBay item.`
     `*/`
    `public function ebayItem()`
    `{`

        `$response = $this->trading_service->getItem(['ItemID' => 'The eBay item ID']);`

        `echo '<pre>';`
        `print_r($response);`
        `echo '</pre>';`

    `}// END - function ebayItem()`

    `/**`
     `* Upload picture to eBay picture service.`
     `*/`
    `public function upSiteHostedPictures()`
    `{`

        `// I simply placed a .png image into storage/app/public for this test. You can put any supported format image`
        `// you would like into storage/app/public`
        `$image = Storage::get('public/name_of_picture.png'); // supported formats (jpg, gif, png)`

        `$response = $this->trading_service->uploadSiteHostedPictures([`

            `'PictureName' => 'image_1',`
            `'PictureSet' => 'Standard',`
            `'PictureUploadPolicy' => 'ClearAndAdd'`

        `], $image);`

        `echo '<pre>';`
        `print_r($response);`
        `echo '</pre>';`

    `}// END - function upSiteHostedPictures()`

    `/**`
     `* Add fixed price item. (Flat rate shipping)`
     `*/`
    `public function addFixedPriceItemFlatRate()`
    `{`

        `// You must first use uploadSiteHostedPictures to get the full picture URL.`

        `$buyer_rquirement_details = [`

            `'ShipToRegistrationCountry' => 'true',`

        `];`

        `$item_specifics = [`

            `'NameValueList' => [`
                `['Name' => 'Brand', 'Value' => ['The Brand']],`
                `['Name' => 'MPN', 'Value' => ['The MPN']]`
            `]`

        `];`

        `$picture_details = [`
            `'GalleryType' => 'Gallery',`
            `'PictureSource' => 'EPS',`
            `'PictureURL' => [`
                `'The full picture URL retrieved from uploadSiteHostedPictures()'`
            `]`
        `];`

        `$return_policy = [`

            `'Description' => 'If not satisfied return for a full refund.',`
            `'RefundOption' => 'MoneyBack',`
            `'ReturnsAcceptedOption' => 'ReturnsAccepted',`
            `'ReturnsWithinOption' => 'Days_14',`
            `'ShippingCostPaidByOption' => 'Buyer',`

        `];`

        `$shipping_details = [`

            `'ExcludeShipToLocation' => ['Africa', 'Asia', 'Central America and Caribbean', 'Europe', 'Middle East', 'North America', 'Oceania',`
                `'Southeast Asia', 'South America', 'Alaska/Hawaii', 'US Protectorates', 'APO/FPO', 'PO Box'],`
            `'ShippingServiceOptions' => [`
                `[`
                    `'FreeShipping' => 'true',`
                    `'ShippingService' => 'UPSGround',`
                    `'ShippingServiceCostCurrencyID' => 'USD',`
                    `'ShippingServiceCost' => '0.00',`
                    `'ShippingServicePriority' => '1',`
                `],`
                `[`
                    `'ShippingService' => 'FedEx2Day',`
                    `'ShippingServiceAdditionalCostCurrencyID' => 'USD',`
                    `'ShippingServiceAdditionalCost' => '2.00',`
                    `'ShippingServiceCostCurrencyID' => 'USD',`
                    `'ShippingServiceCost' => '12.99',`
                    `'ShippingServicePriority' => '2'`
                `]`
            `],`
            `'ShippingType' => 'Flat'`

        `];`

        `$add_fixed_price_item_attributes = [`
            `'AutoPay' => 'false',`
            `'BuyerRequirementDetails' => $buyer_rquirement_details,`
            `'CategoryMappingAllowed' => 'true',`
            `'ConditionID' => '1000',`
            `'Country' => 'US',`
            `'Currency' => 'USD',`
            `'Description' => 'The item description',`
            `'DispatchTimeMax' => '2',`
            `'ItemSpecifics' => $item_specifics,`
            `'ListingDuration' => 'Days_30',`
            `'ListingType' => 'FixedPriceItem',`
            `'PaymentMethods' => ['PayPal'],`
            `'PayPalEmailAddress' => 'pp_email@domain.com',`
            `'PictureDetails' => $picture_details,`
            `'PostalCode' => '90001',`
            `'PrimaryCategory' => ['CategoryID' => '179011'],`
            `'Quantity' => '1',`
            `'ReturnPolicy' => $return_policy,`
            `'ShippingDetails' => $shipping_details,`
            `'Site' => 'US',`
            `'StartPrice' => '49.97',`
            `'Title' => 'The item title'`
        `];`

        `$response = $this->trading_service->addFixedPriceItem($add_fixed_price_item_attributes);`

        `echo '<pre>';`
        `print_r($response);`
        `echo '</pre>';`

    `}// END - function addFixedPriceItemFlatRate()`

`}// END - ExamplesController`

Then just modify the required information in the controller class if need be. Items are commented.

Then point your browser to the url for the method you would like to test.

For example: To test the ebayOfficialTime method simply point your browser to http://yourdomain.extension/ebayOfficialTime

Please feel free to send me any feedback to Rod Shaffer at htmlplus43 at yahoo dot com

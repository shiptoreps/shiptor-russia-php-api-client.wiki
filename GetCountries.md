Данный метод позволяет получить список стран с их символьными кодами. За его реализацию отвечает класс getCountries().

У него нет входных параметров, поэтому для получения списка доступных стран достаточно сделать вызов

    use ShiptorRussiaApiClient\Client\Shiptor,
        ShiptorRussiaApiClient\Client\Core\Response\ErrorResponse;

    require_once $_SERVER['DOCUMENT_ROOT'].'/vendor/autoload.php';

    $shiptor = new Shiptor();

    $response = $shiptor->PublicEndpoint()->getCountries()->send();

    if($response instanceof ErrorResponse):?>
        <p><?php echo $response->getMessage()?></p>
    <?php else:?>
        <?php
        $result = $response->getResult();
        foreach($result->getCountriesList() as $country):?>
            <p><?php echo $country->getCode()?> <?php echo $country->getName()?></p>
        <?php
        endforeach;
        ?>
    <?php
    endif;

В ответ придет список доступных стран с их символьными кодами. Список можно перебирать как массив, вызвав метод getCountriesList(). У каждого элемента этого массива есть вспомогательные методы:

* **getCode()** вернет символьный код страны (например, RU);
* **getName()** вернет название страны.
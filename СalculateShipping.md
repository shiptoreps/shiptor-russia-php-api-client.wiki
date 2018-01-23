Данный метод реализует общий приближенный расчет доставки в зависимости от входных условий

Чтобы использовать этот метод, нужно воспользоваться следующим кодом

`use ShiptorRussiaApiClient\Client\Shiptor;`

`require_once $_SERVER['DOCUMENT_ROOT'].'/vendor/autoload.php';`

`$shiptor = new Shiptor();`

`$shiptor->PublicEndpoint()->calculateShipping()`
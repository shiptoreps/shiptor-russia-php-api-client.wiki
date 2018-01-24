Этот метод позволяет получить список праздничных и выходных дней между двумя датами.

## Список обязательных методов GetDaysOff

### from("<год-месяц-день>")
Задает начальную дату интервала в виде строки формата "год-месяц-день"

### till("<год-месяц-день>")
Задает кнонечную дату интервала в виде строки формата "год-месяц-день"

Чтобы одним вызовом установить обе даты можно воспользоваться вспомогательным методом between()

### between ("<начальная дата>","<конечная дата>");
этот метод идентичен последовательному вызову from () и till(), формат первого и второго аргумента аналогичен методам from() и till()

## Пример запроса

    use ShiptorRussiaApiClient\Client\Shiptor,
        ShiptorRussiaApiClient\Client\Core\Response\ErrorResponse;

    require_once $_SERVER['DOCUMENT_ROOT'].'/vendor/autoload.php';

    $shiptor = new Shiptor();

    $response = $shiptor->PublicEndpoint()->getDaysOff()
    ->between("2017-12-20","2017-12-31")->send();

    if($response instanceof ErrorResponse){

        echo $response->getMessage();

    }else{

        $result = $response->getResult();

        if($result->count() > 0){
        
            foreach($result->getDaysOff() as $dayOff){

                echo $dayOff;

            }

        }

    }

В ответ возвращается список выходных и праздничных дней. Чтобы получить список выходных и праздничных дней в заданном интервале, вызывается метод getDaysOff(), результат которого реализует интерфейс Iterator, позволяющий перебирать его как массив с помощью любого подходящего способа итерации. Каждый элемент этого массива представляет из себя строку вида 2018-01-20 (год-месяц-день).
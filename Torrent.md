
    # composer require coldwinds/torrent-rw

    include 'ПУТЬ-ДО-ФАЙЛА/Torrent.php';
    $file = 'ПУТЬ-ДО-ФАЙЛА-КОТОРЫЙ-ХОТИМ-РАЗДАТЬ';
    $url = 'URL-ДО-ФАЙЛА-КОТОРЫЙ-ХОТИМ-РАЗДАТЬ'; 
    $name = 'ИМЯ РАЗДАЧИ'; //можно написать basename($file)
    $torrentFile = 'ИМЯ ФАЙЛА ТОРРЕНТА'; //без .torrent на конце
    $torrent = new Torrent(array($file), 'udp://tracker.openbittorrent.com:80'); //Добавляем файл и трекер
    $torrent->announce('http://retracker.local/announce'); //Добавляем еще один трекер
    $torrent->url_list(array($url)); //Добавляем Web сида, что бы Ваш файл могли качать с сервера
    $torrent->name($name);
    if ($errors = $torrent->errors()) { //В случае каких ошибок покажем их
    var_dump($errors); 
    exit;
    }
    $torrent->send($torrentFile.'.torrent');
    exit;
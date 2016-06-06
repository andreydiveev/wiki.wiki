Munin plugins for Pinba (via Intaro Pinboard tables).

Request time

    #!/usr/bin/php -q
    <?php
    
    if (@$argv[1] == 'config') {
      echo "graph_category pinba\n";
      echo "graph_vlabel ms\n";
      echo "graph_title Request time\n";
      echo "req_time_90.label 90th percentile of request time\n";
      echo "req_time_95.label 95th percentile of request time\n";
      echo "req_time_99.label 99th percentile of request time\n";
      echo "req_time_100.label Max request time\n";
      exit;
    }
    
    $db = new PDO("mysql:dbname=pinba;host=localhost", 'user', 'password');
    $db->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
    
    $r = $db->query("
        SELECT req_time_90, req_time_95, req_time_99, req_time_100
        FROM pinba.ipm_report_2_by_hostname_and_server report
        WHERE report.server_name = 'protoplan.pro'
        ORDER BY report.created_at DESC
        LIMIT 1;
    ");
    $req = $r->fetch();
    echo "req_time_90.value {$req['req_time_90']}\n";
    echo "req_time_95.value {$req['req_time_95']}\n";
    echo "req_time_99.value {$req['req_time_99']}\n";
    echo "req_time_100.value {$req['req_time_100']}\n";

Requests per sec

    #!/usr/bin/php -q
    <?php
    
    if (@$argv[1] == 'config') {
      echo "graph_category pinba\n";
      echo "graph_vlabel requests\n";
      echo "graph_title Requests per sec\n";
      echo "req_per_sec.label dedicated1730\n";
      exit;
    }
    
    $db = new PDO("mysql:dbname=pinba;host=localhost", 'user', 'password');
    $db->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
    
    $r = $db->query("
        SELECT req_per_sec
        FROM pinba.ipm_report_by_hostname_and_server report
        WHERE report.server_name = 'protoplan.pro'
        ORDER BY report.created_at DESC
        LIMIT 1;
    ");
    $req = $r->fetch();
    echo "req_per_sec.value {$req['req_per_sec']}\n";

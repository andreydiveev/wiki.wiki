PHP:

    /**
     * Accepts binary device_id and returns string device_id in UUID format
     *
     * @param string $deviceId  Binary deviceId
     *
     * @return string
     */
    public static function bin2UUID($deviceId){
        return implode('-', sscanf(bin2hex($deviceId), '%8s%4s%4s%4s%12s'));
    }

    /**
     * Accepts binary uuidv4 (without dahses) and returns string UUID format
     *
     * @param string $binaryUuid  Binary uuid
     *
     * @return string
     */
    public static function uuidBin2Hex($binaryUuid){
        return implode('-', sscanf(bin2hex($binaryUuid), '%8s%4s%4s%4s%12s'));
    }


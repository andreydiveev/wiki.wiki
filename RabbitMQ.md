Export:

    # rabbitmqadmin export rabbit.definitions.json

Allow guest user (/etc/rabbitmq/rabbitmq.config):

    [{rabbit, [{loopback_users, []}]}].

Enable web-interface:

    sudo rabbitmq-plugins enable rabbitmq_management

Delayed messages:

    https://github.com/rabbitmq/rabbitmq-delayed-message-exchange


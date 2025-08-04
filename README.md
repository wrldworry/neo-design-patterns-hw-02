
# neo-design-patterns-hw-02

## Завдання
SOLID-рефакторинг системи повідомлень. Кожен канал (email, sms, push) реалізований як окремий сервіс через інтерфейси. 

## Запуск
```bash
npm install
npx ts-node src/main.ts
```

## Приклад виводу
[LOG]: Sending EMAIL to user@example.com
Email sent to user@example.com: Ваш платіж оброблено успішно!
[LOG]: Sending SMS to +1234567890
SMS sent to +1234567890: Ваш платіж оброблено успішно!
[LOG]: Sending PUSH to device-token-123
Push sent to device-token-123: Ваш платіж оброблено успішно!

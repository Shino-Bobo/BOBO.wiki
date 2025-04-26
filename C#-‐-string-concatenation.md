For the code below, can I use

 
string firstName = "Bob";

string message = "Hello";

Console.WriteLine(message+firstName);

<img width="632" alt="Screenshot 2025-04-26 at 5 03 46 PM" src="https://github.com/user-attachments/assets/83bf31bf-da40-4faa-a5f1-4ca4dad95092" />





<img width="699" alt="Screenshot 2025-04-26 at 8 33 39 PM" src="https://github.com/user-attachments/assets/87bd441d-ac89-4069-b460-8ea87ef70a32" />
<img width="420" alt="Screenshot 2025-04-26 at 8 33 50 PM" src="https://github.com/user-attachments/assets/e9e33485-2a74-47ca-a458-8533775805ba" />

Solution
string projectName = "ACME";
string englishLocation = $@"c:\Exercise\{projectName}\data.txt";
Console.WriteLine($"View English output:\n\t\t{englishLocation}\n");

string russianMessage = "\u041f\u043e\u0441\u043c\u043e\u0442\u0440\u0435\u0442\u044c \u0440\u0443\u0441\u0441\u043a\u0438\u0439 \u0432\u044b\u0432\u043e\u0434";
string russianLocation = $@"c:\Exercise\{projectName}\ru-RU\data.txt";
Console.WriteLine($"{russianMessage}:\n\t\t{russianLocation}\n");



<img width="1216" alt="Screenshot 2025-04-26 at 8 33 16 PM" src="https://github.com/user-attachments/assets/41c42bdb-0052-4ae8-8f62-8b66f345e517" />

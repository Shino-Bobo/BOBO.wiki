Today I learnt variable.

1. Variable types include string, int, double, bool, char, decimal.
<img width="856" alt="Variable Types" src="https://github.com/user-attachments/assets/6ab415fd-cf04-4cc6-b1a2-8c356ee5786f" />
2. Variables have two ways to execute, var = variable value 
<img width="856" alt="Screenshot 2025-04-24 at 11 12 20 AM" src="https://github.com/user-attachments/assets/41ae29ab-be5f-4496-a196-4e6c85b46658" />
3. var message & Console.WriteLine("hello world");
<img width="856" alt="Screenshot 2025-04-24 at 11 12 39 AM" src="https://github.com/user-attachments/assets/7dd7457e-01ea-4dd2-ade3-41ef2319f805" />

<img width="856" alt="Screenshot 2025-04-24 at 11 12 46 AM" src="https://github.com/user-attachments/assets/6a55adf2-e05d-4969-bfe0-f2f2d25dc5f0" />

Q1: how to add spaces between words
int message = 3;
double temperature = 34.4;
Console.Write("Hello Bob!" +"" + "You have" + message + "messages in your inbox." + "The temperature is" + temperature + "celsius.");
<img width="721" alt="Screenshot 2025-04-24 at 12 27 57 PM" src="https://github.com/user-attachments/assets/bca77bbb-8fac-4909-8f47-d7210d9c3c35" />
I gave it another try, but still come up with the same output.
int message = 3;
double temperature = 34.4;
Console.Write("Hello Bob!");
Console.Write("You have");
Console.Write(message + "messages");
Console.Write("in your inbox.");
Console.Write("The temperature is" + temperature + "celsius.");

ps: 

<img width="856" alt="Screenshot 2025-04-24 at 11 25 17 AM" src="https://github.com/user-attachments/assets/6fea1ba9-2c06-4f6d-be61-13f54dc27a8e" />

solution:
string name = "Bob";
int messages = 3;
decimal temperature = 34.4m;

Console.Write("Hello, ");
Console.Write(name);
Console.Write("! You have ");
Console.Write(messages);
Console.Write(" messages in your inbox. The temperature is ");
Console.Write(temperature);
Console.Write(" celsius.");




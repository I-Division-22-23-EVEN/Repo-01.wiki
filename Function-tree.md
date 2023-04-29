```mermaid
graph TD;
A(Gems Vending machine)-->B(Display Choice);
A-->C(Dispense Product);
A-->D(Payment);
A-->N(Sensors);
B-->E(Choice of items);
B-->F(Price);
B-->G(Display items);
B-->M(Total bills);
C-->H(Check availability);
C-->I(Hold items);
C-->J(Dispense items);
D-->K(Accept money);
D-->L(Store money);
N-->O(Coins);
N-->P(Items);
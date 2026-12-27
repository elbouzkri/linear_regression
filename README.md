# Linear Regression from Scratch

Predicts a car's price from its mileage using simple linear regression trained with gradient descent. It is written in plain Python with no third-party libraries.

## Usage

```bash
make train     # fit the model and save the weights to src/thetas.txt
make predict   # enter a mileage and get an estimated price
```

Run `make train` first, because `make predict` reads the saved weights.

## How it works

1. Load mileage and price pairs from `src/data/data.csv`.
2. Standardize both variables to zero mean and unit variance.
3. Run 500 epochs of batch gradient descent on the mean squared error, with a learning rate of 0.01.
4. Convert the weights back to the original units, so predictions use `price = θ0 + θ1 × mileage`.

This is a 42 curriculum project.

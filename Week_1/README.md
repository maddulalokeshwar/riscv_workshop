# Week 1 — RISC-V Workshop

This week introduced C programming and the RISC-V toolchain. I practiced writing small programs, checking integer limits, compiling for RISC-V, running programs with Spike, and inspecting program execution.

## 1. Sum of numbers from 1 to n

The first exercise uses a C loop to add the integers from 1 through `n`. It introduces variables, loops, compilation, and checking a program’s output.

![Sum from 1 to n](Sum1_n.png)

## 2. C integer types and format specifiers

C integer types have different sizes and ranges. The format specifier passed to `printf` should match the type being printed—for example, `%d` for `int` and `%llu` for `unsigned long long`.

![C integer types and format specifiers](types_of_ints.png)

## 3. Exploring integer limits

These exercises explore how signed and unsigned integer types represent values. An unsigned 64-bit integer can represent values from 0 through \(2^{64}-1\). A signed 64-bit integer uses its range for both negative and positive values.

The screenshots document experiments with unsigned values, powers of two, and the limits of `long long`.

![Unsigned integer exercise](unsigned_highest.png)

![Unsigned 64-bit value exercise](highest_unsigned_1_64.png)

![Unsigned integer exercise](highest_unsigned_2.png)

![Unsigned value using a power of two](highest_unsigned_till%202%20power%20100.png)

![Signed integer exercise](signed_Highest.png)

![Long long integer exercise](highest_long_long_int.png)

![Minimum and maximum long long values](Max_Min_long_long_int.png)

## 4. Custom sum from 1 to 9

This exercise separates the summation routine from the C program that calls it. The custom routine calculates the sum, and the C program prints the returned result.

![Custom sum from 1 to 9](custom_1to9.png)

![C program for the custom sum](program_for_custom_1to9.png)

## 5. Building and debugging

After writing a program, it must be compiled before it can run. Debugging tools help inspect execution and understand how the program progresses.

![Program execution](main_exe.png)

![Debugging output](debug_file.png)

## 6. Git setup

Git tracks changes to project files and lets them be uploaded to a GitHub repository.

![Git setup](git_clone.png)

## What I learned

- Write and compile basic C programs.
- Use loops to calculate sums.
- Match `printf` format specifiers to C data types.
- Explore signed and unsigned integer ranges.
- Build and run RISC-V programs with the workshop toolchain.
- Use debugging output to follow program execution.
- Track project files with Git and GitHub.

---

*This folder contains screenshots documenting the exercises. Add the corresponding source files if you want readers to build and run the programs themselves.*
_**Trap entry stuct:**_

**step 1:**  Store all registers except x2(sp) on the new stack frame; swap the stack pointer with sscratch register; Store other info on the tf; save tf in a0 (function args are passed throug register a0); jump to handle_trap();
![trap_entryupdated](https://user-images.githubusercontent.com/7608868/58948855-bd32f680-87a8-11e9-8ca5-1ef393618b92.png)

**step 2:** Note that there will be three different scenarios where the machine will change its mode(trap):
* faults and other exceptions : Page faults and illegal instruction exceptions will be handled accordingly.
* custom ecalls to jump to priv code (pseg1) :We can trap because of the custom ecalls from within the pseg_0 code. We move 1 in gp to differentiate between custom ecalls and the final test finish ecall.
    ![ecall](https://user-images.githubusercontent.com/7608868/58935915-29ebc800-878c-11e9-8bf4-7eb6260df026.png)
* Final Ecall: We store 0 in gp 

  ![final_ecall_test_pass](https://user-images.githubusercontent.com/7608868/58935917-2a845e80-878c-11e9-82fa-b36b38160e1b.png)

Here we observe that handle_trap() fn redirects custom ecalls to save_tfaddr and the final ecall to termination.
![handle_trap_checks](https://user-images.githubusercontent.com/7608868/58935918-2a845e80-878c-11e9-826d-84917cd8cd9e.png)


**Step 3:** 
ao(x10) at this point, contains the trap frame's address so we store this info in memory because the value of a0 can change during the execution of pseg1 code. Next, we jump to pseg_1 code, execute it and jump back to finish_ecall. Finish_ecall restores the tfaddr in a0, updates epc value in the tf and calls pop_tf.

![savex10_run_jumpto_pop](https://user-images.githubusercontent.com/7608868/58935923-2bb58b80-878c-11e9-8060-71bc87eb8672.png) 


**Step 4:**  pop_tf restores the whole register state to the initial state ie the state before entering the trap, updates the sepc, and srets. The execution then continues on with the pseg_0 code until it hits the test end. Then the execution jumps to RVTEST_PASS macro which calls the final ecall(gp=0).

![poptf](https://user-images.githubusercontent.com/7608868/58935919-2b1cf500-878c-11e9-99b8-b993a4a8c461.png)

**IMPORTANT NOTE**  
Whenever we trap we create a new trapframe, or whenever we call another fn we create a new stack frame. This in turn results in the fact that the value of s0(frame pointer) is bound to change upon every trap entry and fn calls. This happens before we could even save the registers on the trap frame as we need to make space for the trap frame. 
Here line 10645 show that value of s0 changes before the saving-the-register part.
![s0valuechange](https://user-images.githubusercontent.com/7608868/58935921-2b1cf500-878c-11e9-8658-0392b645fce5.png) 

A temporary fix to this problem would be to remove s0 from the available pool of registers for test sequence code (pseg_0 and pseg_1)
![remove s0](https://user-images.githubusercontent.com/7608868/58935920-2b1cf500-878c-11e9-98df-26d290a9edad.png)

Useful Commands :

_**Change sequence mix:**_ Edit Torture/config.

_**Generate only asm file**_: sbt: `generator/run`

_**generate and run on spike**_: sbt: `testrun/run`

_**generate and run both on spike and rtlsim:**_ sbt: `testrun/run -c /home/k/rocket-chip/emulator/emulator-freechips.rocketchip.system-DefaultConfig` (change the path as per your req)

**_compile a custom assembly file in virtual env:_** 
`riscv64-unknown-elf-gcc -nostdlib -nostartfiles -mcmodel=medany -DENTROPY=0xd127c7f -I/home/k/rocket-chip/torture/env/v -T/home/k/rocket-chip/torture/env/v/link.ld /home/k/rocket-chip/torture/env/v/entry.S /home/k/rocket-chip/torture/env/v/*.c test.S -o test.run` (change the paths as per your req)

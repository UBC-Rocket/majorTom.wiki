Based on section 30 of the [STM32F446 Reference Manual](http://www.st.com/content/ccc/resource/technical/document/reference_manual/4d/ed/bc/89/b5/70/40/dc/DM00135183.pdf/files/DM00135183.pdf/jcr:content/translations/en.DM00135183.pdf)

## Main Features
* Supports CAN 2.0 A and B with standard and extended identifiers
* Bit rates up to 1 Mbit/s
* Time triggered communication option
* 3 transmit mailboxes
* Configurable transmit priority
* 2 receive FIFOs with 3 stages
* 28 scalable filter banks
* Configurable FIFO overrun
* Time stamps on SOF transmission and reception
* Dual CAN master/slave configuration

## Modes
### Operating Modes
* Initialization mode
	* Used to configure settings
	* Cannot send or receive messages
* Normal mode
	* Used to send and receive messages
	* Must synchronize before entering this mode (11 consecutive recessive bits on the bus)
* Sleep mode (low power)
	* Default mode after hardware reset
	* Cannot send or receive messages but can access mailboxes 
	* Can wake up manually or on detection of bus activity
### Test Modes
* Silent mode
	* Can receive messages but cannot send anything (messages, acknowledge bits, error frames, etc.)
* Loop back mode
	* Internal feedback from Tx to Rx
* Loop back combined with silent mode

### Debug Mode
* When the MCU enters debug mode the bxCAN can continue to operate normally or stop

## Functional Description
### Transmission handling
* There are 3 transmit mailboxes
* To transmit a message, select an empty mailbox and provide the identifier, data length code, and data, then request transmission. Transmission occurs once the mailbox has the highest priority and the bus is idle.
* Transmit priority can be determined by identifier (lowest identifier value has highest priority) or by request order (FIFO)
* Transmit requests can be aborted
### Time triggered communication mode
* Supported using an internal counter and non automatic retransmission mode
### Reception handling
* There are 2 receive FIFOs with 3 stages each
* Valid messages (no errors and passed through filtering) are received and stored in the FIFO, where they are available in the output mailbox
* FIFO overrun can be configured to discard the incoming message or overwrite the last message
### Identifier filtering
* There are 28 configurable and scalable filter banks
* Each filter bank can be scaled to provide one 32 bit identifier or two 16 bit identifiers
* The filters can be configured in mask or identifier list mode
	* In mask mode the filter identifier is associated with a mask specifying bits as "must match" or "don't care"
	* In identifier list mode a second filter identifier is specified instead of a mask
* Received messages are given an associated filter match index to assist copying the data to the correct SRAM location (there is a priority for assigning this value if the message passes through multiple filters)
### Error management
* A transmit error counter and receive error counter get incremented/decremented according to the error condition
* If the transmit error counter is greater than 255, Buss-Off state is reached, where messages can no longer be transmitted or received (exiting this mode requires 128 occurrences of 11 consecutive recessive bits on the bus)
### Bit timing
_not sure what this is about_

## Interrupts
* There are 4 interrupt vectors and each interrupt can be enabled or disabled
* Transmit interrupts can be generated when a mailbox becomes empty
* Receive interrupts can be generated when a new message is received, on FIFO full condition, or on FIFO overrun condition
* Other interrupts can be generated on an error condition, wakeup condition, or entry into sleep mode
## Registers
* See the reference manual
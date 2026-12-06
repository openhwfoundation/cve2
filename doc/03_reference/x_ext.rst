..    Copyright (c) 2026, Luis Waucquez, CEIMM-UPM
..    SPDX-License-Identifier: Apache-2.0 WITH SHL-2.1

.. _x_ext:

eXtension Interface
===================

The eXtension interface, also referred to as ``CORE-V-XIF``, enables
CVE2 to support additional custom or standardized instructions without
modifying the processor RTL. These instructions are implemented by an
external coprocessor connected to CVE2 through the eXtension interface.

The interface provides tightly coupled access to the CVE2 register file,
allowing the coprocessor to receive source operands and return results
for register file writeback.

The eXtension interface is enabled through the ``XInterface`` parameter,
which is disabled by default.

The eXtension interface enables extension of CVE2 with:

* Custom ALU type instructions.
* Custom load/store type instructions.
* Custom CSRs and related instructions.

Control-Tranfer type instructions (e.g. branches and jumps) are not supported via the eXtension interface.

CORE-V-XIF
----------

The eXtension interface of complies to the [X-IF]_ v1.0.0 specification. The reader is deferred to [X-IF]_ for explanation of the
interface protocol and semantics. This section lists the top-level interface signals and clarifies their mapping to the corresponding
CVE2 SystemVerilog interfaces.


Parameters
----------
:file:`rtl/cve2_pkg.sv`

The :term:`CV-X-IF` specification defines several configurable parameters.
These parameters determine the interface widths, the number of available
source operands, and the maximum number of outstanding instructions.
The coprocessor must take these parameters into account and comply with their configuration to ensure compatibility with the processor.

+------------------------------+------------------------+-----------------------+--------------------------------------------------------------------+
| Name                         | Type                   | Value                 | Description                                                        |
+==============================+========================+=======================+====================================================================+
| ``X_NUM_RS``                 | int unsigned           | 3                     | Number of register file read ports that can be used by the         |
|                              |                        |                       | eXtension interface.                                               |
|                              |                        |                       | Instructions requiring ``rs3`` are only supported when             |
|                              |                        |                       | ``XInterface`` is enabled.                                         |
+------------------------------+------------------------+-----------------------+--------------------------------------------------------------------+
| ``X_ID_WIDTH``               | int unsigned           | 4                     | Identification (``id``) width for the eXtension interface.         |
+------------------------------+------------------------+-----------------------+--------------------------------------------------------------------+
| ``X_RFR_WIDTH``              | int unsigned           | 32                    | Register file read access width for the eXtension interface.       |
+------------------------------+------------------------+-----------------------+--------------------------------------------------------------------+
| ``X_RFW_WIDTH``              | int unsigned           | 32                    | Register file write access width for the eXtension interface.      |
+------------------------------+------------------------+-----------------------+--------------------------------------------------------------------+
| ``X_HARTID_WIDTH``           | int unsigned           | 32                    | Width of ``hartid`` signals.                                       |
+------------------------------+------------------------+-----------------------+--------------------------------------------------------------------+
| ``X_DUAL_READ``              | int unsigned           | 0                     | Dual read not supported                                            |
+------------------------------+------------------------+-----------------------+--------------------------------------------------------------------+
| ``X_DUAL_WRITE``             | int unsigned           | 0                     | Dual write not supported                                           |
+------------------------------+------------------------+-----------------------+--------------------------------------------------------------------+
| ``X_ISSUE_REGISTER_SPLIT``   | int unsigned           | 0                     | Registers are provided at the same time as issue.                  |
+------------------------------+------------------------+-----------------------+--------------------------------------------------------------------+

The interface parameters determine the width of the data types used
by the issue, register, commit and result interfaces.
The corresponding type definitions are listed below.

+------------------------------------------+----------------------------------------+----------------------------------------------------------------+
| Name                                     | Definition                             | Description                                                    |
+==========================================+========================================+================================================================+
| .. _readregflags:                        | logic [X_NUM_RS+X_DUAL_READ-1:0]       | Vector with a flag per possible source register.               |
|                                          |                                        |                                                                |
| ``readregflags_t``                       |                                        |                                                                |
+------------------------------------------+----------------------------------------+----------------------------------------------------------------+
| .. _writeregflags:                       | logic [X_DUAL_WRITE:0]                 | Bit vector indicating destination registers for write back.    |
|                                          |                                        | The width depends on the ability to perform dual write.        |
| ``writeregflags_t``                      |                                        | The CVE2 does not support dual write.                          |
+------------------------------------------+----------------------------------------+----------------------------------------------------------------+
| .. _id:                                  | logic [X_ID_WIDTH-1:0]                 | Identification of the offloaded instruction.                   |
|                                          |                                        |                                                                |
| ``id_t``                                 |                                        |                                                                |
+------------------------------------------+----------------------------------------+----------------------------------------------------------------+
| .. _hartid:                              | logic [X_HARTID_WIDTH-1:0]             | Identification of the hart offloading the instruction.         |
|                                          |                                        |                                                                |
| ``hartid_t``                             |                                        |                                                                |
+------------------------------------------+----------------------------------------+----------------------------------------------------------------+



Interfaces
----------
:file:`rtl/cve2_top.sv`

.. _x_compressed_if:

Compressed interface
~~~~~~~~~~~~~~~~~~~~

The compressed interface is not implemented in the current version of CVE2. No dedicated interface is provided for offloading compressed
instructions to the coprocessor.


.. _x_issue_if:

Issue interface
~~~~~~~~~~~~~~~

The issue interface allows CVE2 to offload instructions that are not recognized by its instruction decoder.

An issue transaction takes place when both ``x_issue_valid_o`` and ``x_issue_ready_i`` are asserted. The coprocessor indicates whether
it accepts the instruction through the issue response packet. If the instruction is rejected, CVE2 raises an illegal instruction
exception.

+---------------------------+---------------------+-----------------+---------------------------------------------------------------------------------------------------------------+
| Signal                    | Type                | Direction       | Description                                                                                                   |
+===========================+=====================+=================+===============================================================================================================+
| ``x_issue_valid_o``       | logic               | output          | Issue request valid. Indicates that processor wants to offload an instruction.                                |
+---------------------------+---------------------+-----------------+---------------------------------------------------------------------------------------------------------------+
| ``x_issue_ready_i``       | logic               | input           | Issue request ready. The transaction signaled via ``issue_req`` and ``issue_resp`` is accepted when           |
|                           |                     |                 | ``issue_valid`` and  ``issue_ready`` are both 1.                                                              |
+---------------------------+---------------------+-----------------+---------------------------------------------------------------------------------------------------------------+
| ``x_issue_req_o``         | x_issue_req_t       | output          | Issue request packet.                                                                                         |
+---------------------------+---------------------+-----------------+---------------------------------------------------------------------------------------------------------------+
| ``x_issue_resp_i``        | x_issue_resp_t      | input           | Issue response packet.                                                                                        |
+---------------------------+---------------------+-----------------+---------------------------------------------------------------------------------------------------------------+


The ``x_issue_req_t`` packet contains the offloaded instruction and its associated id and hartid.

+------------------------+----------------------------------------+-----------------------------------------------------------------------------------------------------------------+
| Signal                 | Type                                   | Description                                                                                                     |
+========================+========================================+=================================================================================================================+
| ``instr``              | logic [31:0]                           | Offloaded instruction.                                                                                          |
+------------------------+----------------------------------------+-----------------------------------------------------------------------------------------------------------------+
| ``hartid``             | :ref:`hartid_t                         | Identification of the hart offloading the instruction. Its value corresponds to ``hart_id_i``.                  |
|                        | <hartid>`                              |                                                                                                                 |
+------------------------+----------------------------------------+-----------------------------------------------------------------------------------------------------------------+
| ``id``                 | :ref:`id_t                             | Identification of the offloaded instruction.                                                                    |
|                        | <id>`                                  |                                                                                                                 |
+------------------------+----------------------------------------+-----------------------------------------------------------------------------------------------------------------+

The ``x_issue_resp_t`` packet indicates whether the instruction is accepted by the coprocessor, which source registers are required,
and whether the instruction requires a register file writeback.

+------------------------+------------------------+------------------------------------------------------------------------------------------------------------------+
| Signal                 | Type                   | Description                                                                                                      |
+========================+========================+==================================================================================================================+
| ``accept``             | logic                  | Is the offloaded instruction (``id`` and ``hartid``) accepted (1) by the coprocessor or rejected (0)?            |
+------------------------+------------------------+------------------------------------------------------------------------------------------------------------------+
| ``writeback``          | :ref:`writeregflags_t  | Will the coprocessor perform a write-back in the processor to ``rd``?                                            |
|                        | <writeregflags>`       |                                                                                                                  |
+------------------------+------------------------+------------------------------------------------------------------------------------------------------------------+
| ``register_read``      | :ref:`readregflags_t   | Bit vector indicating which source register operands are required by the offloaded instruction.                  |
|                        | <readregflags>`        |                                                                                                                  |
+------------------------+------------------------+------------------------------------------------------------------------------------------------------------------+


Register interface
~~~~~~~~~~~~~~~~~~

+---------------------------+-----------------+-----------------+---------------------------------------------------------------------------------------------------------+
| Signal                    | Type            | Direction       | Description                                                                                             |
+===========================+=================+=================+=========================================================================================================+
| ``x_register_o``          | x_register_t    | output          | Register packet.                                                                                        |
+---------------------------+-----------------+-----------------+---------------------------------------------------------------------------------------------------------+

The ``x_register_valid_o`` and ``x_register_ready_i`` signals are not implemented. The ``x_register_t`` packet is transferred when an issue transaction takes place.

+------------------------+------------------------------+-----------------------------------------------------------------------------------------------------------------+
| Signal                 | Type                         | Description                                                                                                     |
+========================+==============================+=================================================================================================================+
| ``hartid``             | :ref:`hartid_t <hartid>`     | Identification of the hart offloading the instruction. Its value corresponds to ``hart_id_i``.                  |
+------------------------+------------------------------+-----------------------------------------------------------------------------------------------------------------+
| ``id``                 | :ref:`id_t <id>`             | Identification of the offloaded instruction.                                                                    |
+------------------------+------------------------------+-----------------------------------------------------------------------------------------------------------------+
| ``rs[X_NUM_RS-1:0]``   | logic [X_RFR_WIDTH-1:0]      | Register file source operands for the offloaded instruction.                                                    |
+------------------------+------------------------------+-----------------------------------------------------------------------------------------------------------------+
| ``rs_valid``           | :ref:`readregflags_t         | Validity of the register file source operand(s). If register pairs are supported, the validity is signaled for  |
|                        | <readregflags>`              | each register within the pair individually.                                                                     |
+------------------------+------------------------------+-----------------------------------------------------------------------------------------------------------------+

The ``x_register_t`` packet contains up to ``X_NUM_RS`` source operands associated with the offloaded instruction.
CVE2 ties all bits of ``rs_valid`` high when the eXtension interface is enabled.
The source register addresses are extracted from the instruction
encoding as follows:

* ``rs[0]``: ``rs1`` bits [19:15].
* ``rs[1]``: ``rs2`` bits [24:20].
* ``rs[2]``: ``rs3`` bits [31:27].


Commit interface
~~~~~~~~~~~~~~~~

The commit interface informs the coprocessor that an offloaded instruction is no longer speculative and may update architectural state.

CVE2 performs the commit transaction in the same cycle as the issue handshake. Instruction cancellation is not supported, and
``commit_kill`` is tied low.

+---------------------------+-----------------+-----------------+----------------------------------------------------------------------------------------------------+
| Signal                    | Type            | Direction       | Description                                                                                        |
+===========================+=================+=================+====================================================================================================+
| ``x_commit_valid_o``      | logic           | output          | Commit request valid. CVE2 commits instruction during issue stage.                                 |
+---------------------------+-----------------+-----------------+----------------------------------------------------------------------------------------------------+
| ``x_commit_o``            | x_commit_t      | output          | Commit packet.                                                                                     |
+---------------------------+-----------------+-----------------+----------------------------------------------------------------------------------------------------+

The ``x_commit_t`` packet contains information about the instruction to be committed or killed.

+--------------------+--------------------------------------+--------------------------------------------------------------------------------------------------------+
| Signal             | Type                                 | Description                                                                                            |
+====================+======================================+========================================================================================================+
| ``hartid``         | :ref:`hartid_t <hartid>`             | Identification of the hart offloading the instruction. Its value corresponds to ``hart_id_i``.         |
+--------------------+--------------------------------------+--------------------------------------------------------------------------------------------------------+
| ``id``             | :ref:`id_t <id>`                     | Identification of the offloaded instruction.                                                           |
|                    |                                      | Valid when ``x_commit_valid_o`` is 1.                                                                  |
+--------------------+--------------------------------------+--------------------------------------------------------------------------------------------------------+
| ``commit_kill``    | logic                                | If ``x_commit_valid_o`` is 1 and ``commit_kill`` is 0, then the processor                              |
|                    |                                      | guarantees that the offloaded instruction (``id``) and any older                                       |
|                    |                                      | (i.e. preceding) instructions are no longer speculative, will not get killed                           |
|                    |                                      | (e.g. due to misspeculation or an exception in a preceding instruction),                               |
|                    |                                      | and are allowed to be committed.                                                                       |
|                    |                                      |                                                                                                        |
|                    |                                      | CVE2 ties this signal low and commits each issued instruction individually.                            |
+--------------------+--------------------------------------+--------------------------------------------------------------------------------------------------------+

Result interface
~~~~~~~~~~~~~~~~

The result interface allows the coprocessor to signal the completion of an offloaded instruction and, when required, return data for
register file writeback.

When the eXtension interface is enabled, ``x_result_ready_o`` is tied high, indicating that the interface is always ready to accept results.
Despite this, the current CVE2 implementation handles instructions requiring register file writeback through multicycle execution and does
not support writeback during the issue handshake cycle. As a result, these instructions must return their result no earlier than the cycle
following the issue handshake.
A result transaction is required for every accepted instruction, including instructions that do not require a register file writeback.

+---------------------------+-----------------+-----------------+------------------------------------------------------------------+
| Signal                    | Type            | Direction       | Description                                                      |
+===========================+=================+=================+==================================================================+
| ``x_result_valid_i``      | logic           | input           | Result request valid.                                            |
+---------------------------+-----------------+-----------------+------------------------------------------------------------------+
| ``x_result_ready_o``      | logic           | output          | Result request ready. CVE2 ties this signal high.                |
+---------------------------+-----------------+-----------------+------------------------------------------------------------------+
| ``x_result_i``            | x_result_t      | input           | Result packet.                                                   |
+---------------------------+-----------------+-----------------+------------------------------------------------------------------+

The coprocessor sends the data response to the processor through the ``x_result_t`` packet.

+---------------+----------------------------------------+---------------------------------------------------------------------------------------------------------------+
| Signal        | Type                                   | Description                                                                                                   |
+===============+========================================+===============================================================================================================+
| ``hartid``    | :ref:`hartid_t <hartid>`               | Identification of the hart offloading the instruction. Its value should match ``hart_id_i``.                  |
+---------------+----------------------------------------+---------------------------------------------------------------------------------------------------------------+
| ``id``        | :ref:`id_t <id>`                       | Identification of the offloaded instruction.                                                                  |
+---------------+----------------------------------------+---------------------------------------------------------------------------------------------------------------+
| ``data``      | logic [X_RFW_WIDTH-1:0]                | Register file write data value.                                                                               |
+---------------+----------------------------------------+---------------------------------------------------------------------------------------------------------------+
| ``rd``        | logic [4:0]                            | Register file destination address.                                                                            |
+---------------+----------------------------------------+---------------------------------------------------------------------------------------------------------------+
| ``we``        | :ref:`writeregflags_t <writeregflags>` | Register file write enable.                                                                                   |
+---------------+----------------------------------------+---------------------------------------------------------------------------------------------------------------+


In-flight instruction management
--------------------------------

:file:`rtl/cve2_id_stage.sv`

CVE2 supports up to ``X_INSTR_INFLIGHT`` outstanding instructions over the eXtension interface. Instructions are issued in order,
while the coprocessor may complete them out of order.

Instructions that do not require a register file writeback allow the pipeline to continue execution once the issue handshake has
completed. In contrast, instructions requiring a register file writeback are handled as multi-cycle instructions
(see :ref:`pipeline-details` for more details), stalling the pipeline until the corresponding result is received from the coprocessor.

Outstanding instructions are tracked using a scoreboard containing one bit per instruction ID. The corresponding bit is set when an
instruction is accepted by the coprocessor and cleared when its result is received.

The instruction ID counter is incremented after each accepted instruction and wraps around to 0 after reaching
``X_INSTR_INFLIGHT``-1. Both the scoreboard and the instruction ID counter are cleared on reset.

If the scoreboard bit associated with the next instruction ID is still set, CVE2 stalls instruction issue until the corresponding
outstanding instruction completes. This prevents the reuse of instruction IDs that are still in flight.


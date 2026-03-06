# VERILOG-Project
VIVADO Code for Pedestrian Crossing Signal
`timescale 1ns / 1ps
//////////////////////////////////////////////////////////////////////////////////
// Pedestrian Crossing Signal Controller using FSM
// Abstraction : Dataflow-oriented FSM
// Type        : Moore Machine
//////////////////////////////////////////////////////////////////////////////////

module Pedestrian_Crossing (
    input  clk,
    input  reset,
    input  ped_button,

    output car_red,
    output car_yellow,
    output car_green,
    output ped_red,
    output ped_green
);

    // -------------------------------------------------
    // State & counter registers
    // -------------------------------------------------
    reg [1:0] state;
    reg [3:0] count;

    // -------------------------------------------------
    // State encoding
    // -------------------------------------------------
    parameter S0 = 2'b00; // Cars Green, Ped Red
    parameter S1 = 2'b01; // Cars Yellow
    parameter S2 = 2'b10; // Cars Red, Ped Green
    parameter S3 = 2'b11; // All Red

    // -------------------------------------------------
    // Sequential logic (state & counter update)
    // -------------------------------------------------
    always @(posedge clk or posedge reset) begin
        if (reset) begin
            state <= S0;
            count <= 4'b0000;
        end else begin
            count <= count + 1'b1;

            case (state)
                S0: if (ped_button) begin
                        state <= S1;
                        count <= 4'b0000;
                    end

                S1: if (count == 4'd3) begin
                        state <= S2;
                        count <= 4'b0000;
                    end

                S2: if (count == 4'd7) begin
                        state <= S3;
                        count <= 4'b0000;
                    end

                S3: if (count == 4'd3) begin
                        state <= S0;
                        count <= 4'b0000;
                    end

                default: begin
                        state <= S0;
                        count <= 4'b0000;
                end
            endcase
        end
    end

    // -------------------------------------------------
    // Dataflow output logic (continuous assignments)
    // -------------------------------------------------
    assign car_green  = (state == S0);
    assign car_yellow = (state == S1);
    assign car_red    = (state == S2) || (state == S3);

    assign ped_green  = (state == S2);
    assign ped_red    = (state == S0) || (state == S1) || (state == S3);

endmodule

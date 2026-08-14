MODULE ?= $(error MODULE is required — run: make sim MODULE=<block_name>)
VERILATOR_FLAGS ?= -Wall

.PHONY: lint sim clean

lint:
	verilator --lint-only $(VERILATOR_FLAGS) -Irtl/ rtl/$(MODULE).sv

sim:
	verilator $(VERILATOR_FLAGS) --binary --trace-fst -j 0 -Irtl/ --top-module $(MODULE)_tb rtl/*.sv tb/$(MODULE)_tb.sv -o sim_$(MODULE)
	./obj_dir/sim_$(MODULE)

clean:
	rm -rf obj_dir waves/

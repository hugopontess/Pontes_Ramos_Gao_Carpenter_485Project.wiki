The process flow diagram (PFD) for the suggested process is shown below in figure x. <br>

![PFD](https://github.com/hugopontess/Pontes_Ramos_Gao_Carpenter_485Project/blob/master/Images%20for%20Final%20Report/PFD.jpg) <br>
**Figure 1.** Process flow diagram for the production of Cumene process (Unit 800). <br>

As shown in the PFD, the reactants are fed from their respective tanks (not shown on the PFD) and then pumped to their respective pressures. After being pumped, the reactants are mixed, vaporized, and heated in the fired heater to the optimal temperature and then fed into the shell-and-tube reactor. The two reactions that occur in the reactor are as follows with the reaction kinetics listed in the Appendix: <br>

<img src="https://latex.codecogs.com/gif.latex?C_{3}H_{6}\;&space;&plus;\;&space;C_6H_6\;&space;\rightarrow&space;\;&space;C_9H_{12}\;&space;\;&space;\;&space;\;&space;\;&space;" title="C_{3}H_{6}\; +\; C_6H_6\; \rightarrow \; C_9H_{12}\; \; \; \; \; (1)" /></a> <br>
<img src="https://latex.codecogs.com/gif.latex?C_3H_6\;&space;&plus;\;&space;C_9H_{12}\;&space;\rightarrow&space;\;&space;C_{12}H_{18}\;&space;\;&space;\;&space;\;&space;\;&space;" title="C_3H_6\; +\; C_9H_{12}\; \rightarrow \; C_{12}H_{18}\; \; \; \; \; (2)" /></a> <br>

C3H6 is propylene, C6H6 is benzene, C9H12 is cumene, and C12H18 is p-diisopropyl benzene (p-DIPB). These reactions are exothermic and the heats of reaction are utilized to produce high-pressure steam from boiler feed water in the reactor. The stream leaving the reactor is sent to a flash drum where the fuel gas impurities are separated. This fuel gas will be used as fuel for a furnace in another on-site process. The bottom liquid stream from the flash drum is then sent to the first tray distillation column where benzene is separated as the distillate product and then recycled. The bottoms product is sent to the second tray distillation column where the cumene product is separated from p-DIPB. <br>

Benzene, propylene, propane, cumene, and P-diisopropyl benzene are the components in this process, all hydrocarbons. We used the Soave-Redlich-Kwong (SRK) thermodynamic model in our ASPEN simulation. SRK is commonly used for systems containing hydrocarbons and light gases. All these compounds are non-polar because they contain only carbon and hydrogen meaning interactions between these compounds (particularly in the liquid phase) will most likely be ideal and not require liquid phase activity coefficients. This thermodynamic model yielded reasonable results that were comparable to the project description in Turton.

The details of the process and streams are summarized as a stream flow table that is shown below in table 1. <br>

**Table 1.** Stream flow table that summarizes major stream conditions for the Cumene production process (Unit 800). <br>
![Stream_Table](https://github.com/hugopontess/Pontes_Ramos_Gao_Carpenter_485Project/blob/master/Images%20for%20Final%20Report/Stream_Table.jpg) <br>

Table 1 summarizes the flow conditions for all the streams present in the PFD shown before. This information also provides the manufacturing capacity of this process and allows for yearly revenues and expenses to be calculated from product sales and raw material costs. Similarly, the utilities associated with this process are summarized in table 2 below. <br>

**Table 2.** Utility Stream Table for Unit 800.<br>
![Utility_Table](https://github.com/hugopontess/Pontes_Ramos_Gao_Carpenter_485Project/blob/master/Images%20for%20Final%20Report/Utility_Table.jpg) <br>

Additionally, the equipment summary is available below in table 3. The equipment table lists all the equipment to be purchased and installed as well as the specifications for each piece of equipment. <br>

**Table 3.** Major equipment summary for Unit 800. <br>
![Equip_Summary_1](https://github.com/hugopontess/Pontes_Ramos_Gao_Carpenter_485Project/blob/master/Images%20for%20Final%20Report/equip_summary_1.PNG)
![Equip_Summary_2](https://github.com/hugopontess/Pontes_Ramos_Gao_Carpenter_485Project/blob/master/Images%20for%20Final%20Report/Equip_Summary_2.PNG)
![Equip_Summary_3](https://github.com/hugopontess/Pontes_Ramos_Gao_Carpenter_485Project/blob/master/Images%20for%20Final%20Report/Equip_Summary_3.PNG)
<br>

From the specifications provided by the equipment summary table, each piece of equipment was appropriately costed using the CAPCOST tool. The equipment costs are shown below in table 4 and itemized by piece of equipment.<br>

**Table 4.** Equipment Costs from CAPCOST (CEPCI = 620) <br>
![Itemized_Equip_Costs](https://github.com/hugopontess/Pontes_Ramos_Gao_Carpenter_485Project/blob/master/Images%20for%20Final%20Report/Itemized_Equipment_Costs.PNG) <br>

Similarly, the utility costs were also estimated using the CAPCOST tool. The energy usage of each equipment was obtained from our Aspen simulation. The utility costs are summarized below in table 5. <br>

**Table 5.** Utility Costs Summary <br>
![Utility_Costs](https://github.com/hugopontess/Pontes_Ramos_Gao_Carpenter_485Project/blob/master/Images%20for%20Final%20Report/Utility_Costs.jpg) <br>

Based on the production rate and reactant feed rate shown in the stream flow table, the income from product sales and expenses for raw materials can be calculated. Additionally, other manufacturing related costs, such as costs of operating labor, were calculated based on the equipment summary and utility summary. There are no waste streams in this process so there is no cost associated with waste treatment. <br>

**Table 6.** Raw Materials Costs and Product Sales <br>
![Raw Materials](https://github.com/hugopontess/Pontes_Ramos_Gao_Carpenter_485Project/blob/master/Images%20for%20Final%20Report/Raw%20Materials.PNG) <br>

The price of the propylene/propane stream was provided in Turton and adjusted for inflation from 2012 to 2020.

The annual labor costs were estimated using the correlation derived by Alkhayat and Gerrard [6]. This estimation suggests that we need 2.93 operators per shift to run this plant. We can multiply this value by 4.5 by assuming that 4.5 operators are needed to cover every shift in an year. This results in 14 total operators needed to run this plant in a year. We can then assume that each operator will earn $59,580 per year [7] and this results in an annual labor cost of $834,120 per year. <br>

**Table 7.** Cost Summary and Assumed Values <br>
![Cost%20Summary](https://github.com/hugopontess/Pontes_Ramos_Gao_Carpenter_485Project/blob/master/Images%20for%20Final%20Report/Cost%20Summary.PNG) <br>

Table 7 is a summary of the assumed and calculated values used for the economic analysis for the cumene plant. The cost of land and salvage value were assumed values. The fixed capital investment (without land) was assumed to be the grassroots cost of the plant equipment calculated in CAPCOST as reported in Table 7 above. The working capital was estimated by the formula used in CAPCOST (equation 1). The total capital investment was calculated from the sum of the fixed capital investment and working capital. The cost of operating labor was calculated as described above. The cost of utilities and raw materials were calculated as reported above in Tables 5 and 6. The annual cost of manufacturing was calculated using equation 2. Revenue was estimated from the selling of cumene product and fuel gases as reported in Table 6. The after-tax internal hurdle rate (interest rate, i) of 9% was used in the calculation of a net present value, P of the plant of $78,106,000 from a future value, F of the process in year 10, n of $184,905,000 (see Figure 2 Discrete Non-Discounted Cash-flow Diagram) using the discount factor equation 3.

![Discrete%20Non-Discounted%20Cashflow%20Diagram](https://github.com/hugopontess/Pontes_Ramos_Gao_Carpenter_485Project/blob/master/Images%20for%20Final%20Report/Discrete%20Non-Discounted%20Cashflow%20Diagram.PNG) <br>
**Figure 2.** Discrete Non-Discounted Cash-flow Diagram <br>

![Discrete%20Discounted%20Cashflow%20Diagram](https://github.com/hugopontess/Pontes_Ramos_Gao_Carpenter_485Project/blob/master/Images%20for%20Final%20Report/Discrete%20Discounted%20Cashflow%20Diagram.PNG) <br>
**Figure 3.** Discrete Discounted Cash-flow Diagram <br>

![Cumulative%20Discounted%20Cashflow%20Diagram](https://github.com/hugopontess/Pontes_Ramos_Gao_Carpenter_485Project/blob/master/Images%20for%20Final%20Report/Cumulative%20Discounted%20Cashflow%20Diagram.PNG) <br>
**Figure 4.** Cumulative Discounted Cash-flow Diagram <br>

The cash-flow diagrams for the process are presented in Figures 2, 3, and 4. This process has significant potential as the fixed capital investment is paid for just in the first year's profit alone. The cost of raw materials and revenue is significantly greater than the fixed capital investment due to the high target production rates.

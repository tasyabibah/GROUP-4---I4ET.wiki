// SPDX-License-Identifier: GPL-3.0
pragma solidity >=0.5.0 <0.9.0;

contract WaterLevelSensor {
    uint256 constant MAX_WATER_LEVEL = 500; // Maximum water level in a tank
    uint256 constant WATER_PRICE = 1; // Water price per 50 ml in ether

    uint256 public tank1WaterLevel;
    uint256 public tank2WaterLevel;

    address public company;
    uint256 public totalPayment;

    event WaterRequest(address indexed requester, uint256 amount);
    event WaterLevelUpdate(uint256 tank1Level, uint256 tank2Level);

    constructor() {
        company = msg.sender;
    }

    function updateWaterLevel(uint256 tank1Level, uint256 tank2Level) public {
        require(tank1Level <= MAX_WATER_LEVEL && tank2Level <= MAX_WATER_LEVEL, "Water level exceeds maximum");

        tank1WaterLevel = tank1Level;
        tank2WaterLevel = tank2Level;

        emit WaterLevelUpdate(tank1WaterLevel, tank2WaterLevel);

        if (tank1WaterLevel > 200 && tank1WaterLevel < MAX_WATER_LEVEL && tank2WaterLevel > 200 && tank2WaterLevel < MAX_WATER_LEVEL) {
            uint256 requiredAmount1 = (MAX_WATER_LEVEL - tank1WaterLevel) / 50 * WATER_PRICE;
            uint256 requiredAmount2 = (MAX_WATER_LEVEL - tank2WaterLevel) / 50 * WATER_PRICE;
            uint256 amount = requiredAmount1 + requiredAmount2;
            totalPayment += amount;
            emit WaterRequest(company, amount);
        }
    }

    function withdraw() public {
        require(msg.sender == company, "Only the company can withdraw funds");
        payable(company).transfer(totalPayment);
        totalPayment = 0;
    }

    function deposit() public payable {
        // Accept Ether deposits
    }
    
    function payment(address recipient, uint256 amount) public payable {
        uint256 amountPayment = amount;
        require(amountPayment == totalPayment, "Invalid payment amount");
        totalPayment -= amountPayment;
        payable(recipient).transfer(amountPayment);
    }
}

contract WaterLevelSensorUI {
    WaterLevelSensor public sensor;

    constructor() {
        sensor = new WaterLevelSensor();
    }

    function updateWaterLevel(uint256 tank1Level, uint256 tank2Level) public {
        sensor.updateWaterLevel(tank1Level, tank2Level);
    }

    function getWaterLevels() public view returns (uint256, uint256) {
        return (sensor.tank1WaterLevel(), sensor.tank2WaterLevel());
    }
    
    function makePayment(address recipient, uint256 amount) public payable {
        sensor.payment{value: amount}(recipient, amount);
    }
}

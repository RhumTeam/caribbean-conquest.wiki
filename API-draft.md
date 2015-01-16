## utils:
log()


## world:

getAllPort()

getAllPlayers()

getAllMyShips()

getAllVisibleShips()

getMapType(pos)


## port:

getWarehouseStocks()

getPortProduction()

getState()

getOwner()

generateUnit(unit_type, nb) #cancel also

moveInShip(unit_type, nb, ship_id)

setInTrade(unit_type, nb, price) #return trade_id

cancelTrade(trade_id)

askForSurrender()

attack()


## ship:

getPosition()

getState()

getOwner()

gotoPort(port_id)

estimateTimeToGo(pos)

gotoPosition(pos)

#attackShip(ship_id)

approachShip(ship_id)

askForSurrender()

attack()

moveInPort(unit_type, nb, port_id)



## player:
getStats()
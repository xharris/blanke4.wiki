## Platformer
HC = hardoncollider

Player
- dx (2)
- jump_power (5)
- GRAVITY (8.5)
- dy (0)
- gravity (0)
- can_jump (true)
- body = HC.rectangle
- head = HC.rectangle (smaller width than body, height=1)
- feet = HC.rectangle (smaller width than body, height=1)
- update:
```Lua
    local body_collisions = HC.collisions(self.body)
    local feet_collisions = HC.collisions(self.feet)

    -- left/right movement
    if love.keyboard.isDown("left") then
        self.body:move(-self.dx, 0)
    end
    if love.keyboard.isDown("right") then
        self.body:move(self.dx, 0)
    end

    -- gravity    
    self.dy = self.dy + (self.gravity * dt)
    self.gravity = self.GRAVITY 

    -- body collisions
    for other, seperating_vector in pairs(body_collisions) do
        if other.type == "ground" then
            self.body:move(seperating_vector.x, seperating_vector.y)
        end        
    end 
    
    -- head collisions
    if math.abs(self.dy) > 0 then
    	local head_collisions = HC.collisions(self.head)
        for other, seperating_vector in pairs(head_collisions) do
            if other.type == "ground" then
                self.dy = 0.25
            end
        end
    end

    -- feet collisions
    for other, seperating_vector in pairs(feet_collisions) do
        if other.type == "ground" and math.abs(self.dy) < 1 then
           self.can_jump = true 
        end
        if other.type == "ground" then
            self.dy = 0
            self.gravity = 0
        end
    end
    
    -- jumping
    if love.keyboard.isDown("up") and self.can_jump then
        
        self.dy = -self.jump_power
        self.can_jump = false
    end

    self.body:move(0, self.dy)
    self.x, self.y = self.body:center()

    self.x = self.x - 9
    self.y = self.y - 16
    
    self.head:moveTo(self.x + 9, self.y - 2)
    self.feet:moveTo(self.x + 9, self.y + 34)
```
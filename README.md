local player = game.Players.LocalPlayer
local gui = Instance.new("ScreenGui")
gui.Name = "JingAOV"
gui.ResetOnSpawn = false
gui.Parent = player:WaitForChild("PlayerGui")

-- Main Frame
local main = Instance.new("Frame", gui)
main.Size = UDim2.fromScale(0.35, 0.45)
main.Position = UDim2.fromScale(0.325, 0.275)
main.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
main.BorderSizePixel = 0
main.Active = true
main.Draggable = true

-- Corner
local corner = Instance.new("UICorner", main)
corner.CornerRadius = UDim.new(0, 16)

-- Title Bar
local title = Instance.new("TextLabel", main)
title.Size = UDim2.new(1, 0, 0, 45)
title.BackgroundColor3 = Color3.fromRGB(35, 35, 35)
title.Text = "JingAOV"
title.TextColor3 = Color3.fromRGB(255, 255, 255)
title.Font = Enum.Font.GothamBold
title.TextSize = 20     
title.BorderSizePixel = 0

local titleCorner = Instance.new("UICorner", title)
titleCorner.CornerRadius = UDim.new(0, 16)

-- Button creator
local function createButton(text, posY, callback)
	local btn = Instance.new("TextButton", main)
	btn.Size = UDim2.new(0.8, 0, 0, 40)
	btn.Position = UDim2.new(0.1, 0, posY, 0)
	btn.BackgroundColor3 = Color3.fromRGB(45, 45, 45)
	btn.Text = text
	btn.TextColor3 = Color3.fromRGB(220, 220, 220)
	btn.Font = Enum.Font.Gotham
	btn.TextSize = 16
	btn.AutoButtonColor = true
	btn.BorderSizePixel = 0

	local c = Instance.new("UICorner", btn)
	c.CornerRadius = UDim.new(0, 12)

	btn.MouseEnter:Connect(function()
		btn.BackgroundColor3 = Color3.fromRGB(65, 65, 65)
	end)

	btn.MouseLeave:Connect(function()
		btn.BackgroundColor3 = Color3.fromRGB(45, 45, 45)
	end)

	btn.MouseButton1Click:Connect(function()
		print(text .. " clicked")
		if callback then
			callback()
		end
	end)
	
	return btn
end

-- Buttons
createButton("⚙ Feature 1", 0.25, function()
	print("Feature 1 activated")
end)

createButton("⚙ Feature 2", 0.38, function()
	print("Feature 2 activated")
end)

createButton("⚙ Feature 3", 0.51, function()
	print("Feature 3 activated")
end)

local closeBtn = createButton("❌ Close", 0.70, function()
	gui:Destroy()
end)

-- Tab System (Optional)
local tabs = {}

local function MakeTab(config)
	local tabContainer = Instance.new("Frame", main)
	tabContainer.Name = config.Name
	tabContainer.Size = UDim2.new(1, 0, 1, -45)
	tabContainer.Position = UDim2.new(0, 0, 0, 45)
	tabContainer.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
	tabContainer.BorderSizePixel = 0
	tabContainer.Visible = false
	
	local tabCorner = Instance.new("UICorner", tabContainer)
	tabCorner.CornerRadius = UDim.new(0, 12)
	
	table.insert(tabs, tabContainer)
	return tabContainer
end

local function AddButton(parent, config)
	if not parent then return end
	
	local btn = Instance.new("TextButton", parent)
	btn.Size = UDim2.new(0.9, 0, 0, 35)
	btn.Position = UDim2.new(0.05, 0, 0, #parent:GetChildren() * 40)
	btn.BackgroundColor3 = Color3.fromRGB(45, 45, 45)
	btn.Text = config.Name
	btn.TextColor3 = Color3.fromRGB(220, 220, 220)
	btn.Font = Enum.Font.Gotham
	btn.TextSize = 14
	btn.BorderSizePixel = 0
	
	local btnCorner = Instance.new("UICorner", btn)
	btnCorner.CornerRadius = UDim.new(0, 8)
	
	btn.MouseButton1Click:Connect(function()
		if config.Callback then
			config.Callback()
		end
	end)
	
	return btn
end

-- Example Tabs
local Tab1 = MakeTab({Name = "Script Farm Menu Redz"})
local Tab2 = MakeTab({Name = "Hop Server"})

-- Example Buttons
AddButton(Tab1, {
	Name = "Orange Hub",
	Callback = function()
		pcall(function()
			loadstring(game:HttpGet("https://raw.githubusercontent.com/HieuDepTrai-Z/Dev_Orange/refs/heads/main/OrangeHub.lua"))()
		end)
	end
})

AddButton(Tab2, {
	Name = "Hop to Another Server",
	Callback = function()
		print("Hopping to another server...")
		-- Thêm logic hop server ở đây
	end
})

-- Show first tab by default
if Tab1 then
	Tab1.Visible = true
end

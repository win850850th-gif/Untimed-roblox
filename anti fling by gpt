local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UIS = game:GetService("UserInputService")

local lp = Players.LocalPlayer
local enabled = true

local gui = Instance.new("ScreenGui")
gui.Name = "SoftAntiFlingGUI"
gui.ResetOnSpawn = false
gui.Parent = game.CoreGui

local btn = Instance.new("ImageButton")
btn.Parent = gui
btn.Size = UDim2.fromOffset(60, 60)
btn.Position = UDim2.fromScale(0.85, 0.6)
btn.BackgroundColor3 = Color3.fromRGB(80, 200, 120)
btn.BorderSizePixel = 0
btn.AutoButtonColor = false
btn.Image = "rbxassetid://7072718366"

local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(1, 0)
corner.Parent = btn

local function update()
	btn.BackgroundColor3 = enabled and Color3.fromRGB(80,200,120) or Color3.fromRGB(200,80,80)
end

btn.MouseButton1Click:Connect(function()
	enabled = not enabled
	update()
end)

local dragging, startPos, startInput
btn.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1
	or input.UserInputType == Enum.UserInputType.Touch then
		dragging = true
		startInput = input.Position
		startPos = btn.Position
	end
end)

UIS.InputChanged:Connect(function(input)
	if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement
	or input.UserInputType == Enum.UserInputType.Touch) then
		local delta = input.Position - startInput
		btn.Position = UDim2.new(
			startPos.X.Scale,
			startPos.X.Offset + delta.X,
			startPos.Y.Scale,
			startPos.Y.Offset + delta.Y
		)
	end
end)

UIS.InputEnded:Connect(function()
	dragging = false
end)

local function protect(char)
	local root = char:WaitForChild("HumanoidRootPart")
	RunService.Stepped:Connect(function()
		if not enabled then return end
		local v = root.AssemblyLinearVelocity
		local a = root.AssemblyAngularVelocity
		if v.Magnitude > 90 then
			root.AssemblyLinearVelocity = v * 0.25
		end
		if a.Magnitude > 50 then
			root.AssemblyAngularVelocity = a * 0.25
		end
	end)
end

if lp.Character then
	protect(lp.Character)
end
lp.CharacterAdded:Connect(protect)

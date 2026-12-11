local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")

local player = Players.LocalPlayer
local playerModule = require(player:WaitForChild("PlayerScripts"):WaitForChild("PlayerModule"))
local controlModule = playerModule:GetControls()

local TOOL_NAME = "Dragon Fly"
local MESH_ID = "rbxassetid://94316226"
local TEXTURE_ID = "rbxassetid://94257533"
local ICON_ID = "rbxassetid://94257476"
local SIT_ANIM_ID = "rbxassetid://855828754"

local DRAGON_SCALE = Vector3.new(5.5, 5.5, 5.5)
local FLY_SPEED = 60

local BACK_OFFSET = Vector3.new(0, -1.6, 0.4)
local DRAGON_ROTATION = CFrame.identity
local GRIP_HELD = CFrame.new(0, 0, 0) * CFrame.Angles(0, math.rad(90), 0)

local function clearExisting()
	local backpack = player:FindFirstChild("Backpack")
	if backpack and backpack:FindFirstChild(TOOL_NAME) then
		backpack[TOOL_NAME]:Destroy()
	end
	if player.Character and player.Character:FindFirstChild(TOOL_NAME) then
		player.Character[TOOL_NAME]:Destroy()
	end
end

local function createDragonTool()
	clearExisting()

	local tool = Instance.new("Tool")
	tool.Name = TOOL_NAME
	tool.TextureId = ICON_ID
	tool.RequiresHandle = true
	tool.CanBeDropped = false
	tool.Grip = GRIP_HELD

	local handle = Instance.new("Part")
	handle.Name = "Handle"
	handle.Size = Vector3.new(4, 2, 5)
	handle.Transparency = 0
	handle.CanCollide = false
	handle.Massless = true
	handle.Parent = tool

	local mesh = Instance.new("SpecialMesh")
	mesh.MeshType = Enum.MeshType.FileMesh
	mesh.MeshId = MESH_ID
	mesh.TextureId = TEXTURE_ID
	mesh.Scale = DRAGON_SCALE
	mesh.Parent = handle

	local isEquipped = false
	local isFlying = false
	local velocityMover = nil
	local gyroMover = nil
	local flightLoop = nil
	local currentAnimTrack = nil
	local mountWeld = nil
	local disabledGrip = nil

	local function stopSitAnimation()
		if currentAnimTrack then
			currentAnimTrack:Stop()
			currentAnimTrack:Destroy()
			currentAnimTrack = nil
		end
	end

	local function startSitAnimation(hum)
		stopSitAnimation()
		if SIT_ANIM_ID == "" or not hum then return end

		local animator = hum:FindFirstChildOfClass("Animator") or hum:WaitForChild("Animator", 2)
		if animator then
			local anim = Instance.new("Animation")
			anim.AnimationId = SIT_ANIM_ID
			local track = animator:LoadAnimation(anim)
			track.Priority = Enum.AnimationPriority.Action
			track.Looped = true
			track:Play()
			currentAnimTrack = track
		end
	end

	local function clearMountWeld()
		if mountWeld then
			mountWeld:Destroy()
			mountWeld = nil
		end
		if disabledGrip then
			if disabledGrip.Parent then
				disabledGrip.Enabled = true
			end
			disabledGrip = nil
		end
		handle.Anchored = false
		handle.Massless = true
	end

	local function attachToBack(char, root)
		clearMountWeld()

		for _, desc in ipairs(char:GetDescendants()) do
			if desc:IsA("JointInstance") and desc.Name == "RightGrip" then
				disabledGrip = desc
				desc.Enabled = false
				break
			end
		end

		handle.Anchored = false
		handle.Massless = false
		handle.CFrame = root.CFrame * CFrame.new(BACK_OFFSET) * DRAGON_ROTATION

		local weld = Instance.new("WeldConstraint")
		weld.Name = "DragonBackWeld"
		weld.Part0 = root
		weld.Part1 = handle
		weld.Parent = handle
		mountWeld = weld
	end

	local function stopFlight()
		isFlying = false
		clearMountWeld()
		tool.Grip = GRIP_HELD
		stopSitAnimation()

		if flightLoop then
			flightLoop:Disconnect()
			flightLoop = nil
		end
		if velocityMover then
			velocityMover:Destroy()
			velocityMover = nil
		end
		if gyroMover then
			gyroMover:Destroy()
			gyroMover = nil
		end

		local char = player.Character
		local hum = char and char:FindFirstChildOfClass("Humanoid")
		if hum then
			hum.PlatformStand = false
			hum.AutoRotate = true
		end
	end

	local function startFlight()
		local char = player.Character
		local root = char and char:FindFirstChild("HumanoidRootPart")
		local hum = char and char:FindFirstChildOfClass("Humanoid")
		if not root or not hum then return end

		stopFlight()
		isFlying = true

		hum.PlatformStand = true
		hum.AutoRotate = false
		startSitAnimation(hum)
		attachToBack(char, root)

		velocityMover = Instance.new("BodyVelocity")
		velocityMover.MaxForce = Vector3.new(1e6, 1e6, 1e6)
		velocityMover.Velocity = Vector3.zero
		velocityMover.Parent = root

		gyroMover = Instance.new("BodyGyro")
		gyroMover.MaxTorque = Vector3.new(1e6, 1e6, 1e6)
		gyroMover.P = 15000
		gyroMover.CFrame = root.CFrame
		gyroMover.Parent = root

		flightLoop = RunService.RenderStepped:Connect(function()
			if not isEquipped or not isFlying then return end
			local cam = workspace.CurrentCamera
			local currentChar = player.Character
			local currentRoot = currentChar and currentChar:FindFirstChild("HumanoidRootPart")
			if not cam or not currentRoot or not velocityMover or not gyroMover then return end

			-- Local input vector: Z is negative when pushing forward, positive when pulling back; X is right/left
			local moveVec = controlModule:GetMoveVector()
			local direction = (cam.CFrame.LookVector * -moveVec.Z) + (cam.CFrame.RightVector * moveVec.X)

			if UserInputService:IsKeyDown(Enum.KeyCode.Space) then
				direction += Vector3.new(0, 1, 0)
			end
			if UserInputService:IsKeyDown(Enum.KeyCode.LeftShift) then
				direction -= Vector3.new(0, 1, 0)
			end

			if direction.Magnitude > 0 then
				direction = direction.Unit
			end

			velocityMover.Velocity = direction * FLY_SPEED
			gyroMover.CFrame = cam.CFrame
		end)
	end

	tool.Equipped:Connect(function()
		isEquipped = true
		if not isFlying then
			tool.Grip = GRIP_HELD
		end
	end)

	tool.Unequipped:Connect(function()
		isEquipped = false
		stopFlight()
	end)

	tool.Activated:Connect(function()
		if not isEquipped then return end
		if isFlying then
			stopFlight()
		else
			startFlight()
		end
	end)

	tool.Parent = player:WaitForChild("Backpack")
end

player.CharacterAdded:Connect(function()
	task.wait(0.5)
	createDragonTool()
end)

createDragonTool()

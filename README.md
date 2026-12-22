# GemCode
local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
																--this gets the services that i use for the gem popup animation

local player = Players.LocalPlayer
local gui = script.Parent
local gemLabel = gui:WaitForChild("gemLabel")
																	--this gets the player and the gem textLabel where the gem amount is displayed


local STACK_TIME = 5
local COUNT_SPEED = 0.03
local BOUNCE_SCALE = 1.15 										--here are all the settings that i use for my code stacktime controls how long the popup stays countspeed controls how fast it counts and bouncescale controls how big the bounce gets


local uiScale = gemLabel:FindFirstChildOfClass("UIScale")

if not uiScale then
	uiScale = Instance.new("UIScale") 
	uiScale.Parent = gemLabel
end
																			--this checks if the gemlabel already has a uiscale and creates one if it doesnt


local function getBaseScale()
	local camera = workspace.CurrentCamera
	if not camera then return 1 end
	-- This gets the screen size and makes the gem GUI automatically smaller on smaller screens
	return math.clamp(camera.ViewportSize.X / 1200, 0.55, 1) 
end

local function updateScale()
	uiScale.Scale = getBaseScale()
end

local function connectCamera()
	local camera = workspace.CurrentCamera
	if not camera then return end

	updateScale()
	camera:GetPropertyChangedSignal("ViewportSize"):Connect(updateScale)
end

connectCamera()
workspace:GetPropertyChangedSignal("CurrentCamera"):Connect(connectCamera)
																							--this connects the scaling system to the camera so the gui updates when the screen size changes


local popup = Instance.new("TextLabel")
popup.Name = "GemRewardPopup"
popup.BackgroundTransparency = 1
popup.AnchorPoint = Vector2.new(0.5, 1)
popup.Position = UDim2.new(0.5, 0, 0, -5)
popup.Size = UDim2.new(1, 0, 0, 30)
popup.Font = Enum.Font.GothamBold
popup.Text = ""
popup.TextColor3 = Color3.fromRGB(80, 255, 130)
popup.TextStrokeTransparency = 0.35
popup.TextScaled = true
popup.Visible = false
popup.Parent = gemLabel
																										--this creates the green text popup that appears above the gem counter when you earn gems

local popupScale = Instance.new("UIScale")
popupScale.Scale = 0.8
popupScale.Parent = popup
																														--this creates a uiscale for the popup and starts it at 80% size


local bounceTween
local currentBounce = 0

local function bounce()
	currentBounce += 1
	local thisBounce = currentBounce
	local baseScale = getBaseScale()

	if bounceTween then
		bounceTween:Cancel()
	end

	uiScale.Scale = baseScale

	local up = TweenService:Create(
		uiScale,
		TweenInfo.new(0.1, Enum.EasingStyle.Back, Enum.EasingDirection.Out),
		{Scale = baseScale * BOUNCE_SCALE}
	)

	bounceTween = up
	up:Play()

	up.Completed:Once(function()
		if thisBounce ~= currentBounce then return end

		local down = TweenService:Create(
			uiScale,
			TweenInfo.new(0.15, Enum.EasingStyle.Quad, Enum.EasingDirection.Out),
			{Scale = getBaseScale()}
		)

		bounceTween = down
		down:Play()
	end)
end
																									--this makes the gem counter bounce when you earn gems It first grows bigger and then smoothly returns to its normal size


local stackedGems = 0
local displayedGems = 0
local stackId = 0
local counting = false
																						--these variables keep track of how many gems you earn and make sure multiple rewards can stack into one popup


local function showReward(amount)
	stackedGems += amount
	stackId += 1

	local thisStack = stackId

	popup.Visible = true
	popup.TextTransparency = 0
	popup.Text = "+" .. tostring(displayedGems)

	bounce()

	if not counting then
		counting = true

		task.spawn(function()
			while displayedGems < stackedGems do
				displayedGems += 1
				popup.Text = "+" .. tostring(displayedGems)

				task.wait(COUNT_SPEED)
			end

			counting = false
		end)
	end

	task.delay(STACK_TIME, function()
		if thisStack ~= stackId then return end

		local fade = TweenService:Create(
			popup,
			TweenInfo.new(0.25),
			{TextTransparency = 1}
		)

		fade:Play()
		fade.Completed:Wait()

		if thisStack == stackId then
			popup.Visible = false
			stackedGems = 0
			displayedGems = 0
		end
	end)
end
																	--this function shows the reward popup counts the gems upwards combines rewards earned close together and fades the popup away after 5 seconds


local function connectGems()
	local leaderstats = player:WaitForChild("leaderstats")
	local gems = leaderstats:WaitForChild("Gems")

	local previousValue = gems.Value

	gemLabel.Text = "Gems: " .. tostring(gems.Value)

	gems:GetPropertyChangedSignal("Value"):Connect(function()
		local newValue = gems.Value
		local difference = newValue - previousValue

		gemLabel.Text = "Gems: " .. tostring(newValue)

		if difference > 0 then
			showReward(difference)
		end

		previousValue = newValue
	end)
end
																								--this checks whenever your gem amount changes, updates the gem counter and shows the popup if you earn more gems


connectGems()
																										--this starts the entire gem system

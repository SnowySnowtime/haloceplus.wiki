# Halo CE+ Project Shared Content
This addon contains the weaponry and light code for the vehicles. Below will detail how projectile defining works.
If you have a projectile that you made and wish to have included in the addon, create a pull request and I'll review the code.
 
***
 
From autorun/halo_shared.lua
```
More can be added over time if necessary. If so, add it here, 
and in lua/server misc_halo_functions,  add a function that calls your entity.

The rest of this code is just AVX. I needed to modify it each time to replace shit, but it was
getting complicated having to have both AVX and custom hooks,
so I just included it in here. I'm keeping track of AVX for any updates and will reflect them
in here as needed.

Arctic's Vehicle Extensions written by Arctic.
```
We are writing these here so the server and client understands that these exist.
```
HALO = HALO or {} -- "base" Halo fork of Arctic's Vehicle Extensions. It does not use an unique projectile, so don't use this.
H3 = H3 or {} -- H3 Scorpion
HCE = HCE or {} -- Rocket Hogs
HCS = HCS or {} -- HCE Scorpion
SWR = SWR or {} -- Wraith
SAA = SAA or {} -- Wraith AA (wip)
SNG = SNG or {} -- Gauss Hogs
SWTYR = SWTYR or {} -- Tyrant AA Gun (wip)
- Copy one from above, rename it to something, then move on to lua/server/misc_halo_functions. 
They need to look like how they appear above, and preferably, has a comment next to it.
```
***
From server/misc_halo_functions.lua
```
This is just about how it works. 
Create a new projectile, replace (local projectile = ) with yours, 
make sure the function begins with the one you made in halo_shared.
So if i added one like HWA, I'd need to do HWA.FirePhysProjectile in here and in the weapon code.
This is how I fine tune the traveling particle effects and gravity.

Don't touch anything else unless you KNOW what you are doing.
There's a reason why the only change is (local projectile = ).
```
Here's an example -
```
function HALO.FirePhysProjectile( data )
	if not data then return end
	if not istable( data.filter ) then return end
	if not isvector( data.shootOrigin ) then return end
	if not isvector( data.shootDirection ) then return end
	if not IsValid( data.attacker ) then return end
	if not IsValid( data.attackingent ) then return end

	local projectile = ents.Create( "h3_tankprojectile" ) -- The projectile that is swapped to, from the base simfphys tankprojectile.
	projectile:SetPos( data.shootOrigin )
	projectile:SetAngles( data.shootDirection:Angle() )
	projectile:SetOwner( data.attackingent )
	projectile.Attacker = data.attacker
	projectile.AttackingEnt = data.attackingent 
	
	local filter = data.filter 
	table.insert( filter, projectile )

	projectile.Force = data.Force and data.Force or 100
	projectile.MuzzleVelocity = data.MuzzleVelocity
	projectile.Damage = data.Damage and data.Damage or 100
	projectile.BlastRadius = data.BlastRadius and data.BlastRadius or 200
	projectile.BlastDamage = data.BlastDamage and data.BlastDamage or 50
	projectile:SetBlastEffect( isstring( data.BlastEffect ) and data.BlastEffect or "simfphys_tankweapon_explosion" )
	projectile:SetSize( data.Size and data.Size or 1 )
	projectile.Filter = filter
	projectile:Spawn()
	projectile:Activate()
end
```
We now apply this in the weapon code
```
local function cannon_fire(ply,vehicle,shootOrigin,shootDirection)

	vehicle:EmitSound("scorpionfire")
	
	vehicle:GetPhysicsObject():ApplyForceOffset( -shootDirection * 900000, shootOrigin )
	
	local projectile = {}
		projectile.filter = vehicle.VehicleData["filter"]
		projectile.shootOrigin = shootOrigin
		projectile.shootDirection = shootDirection
		projectile.attacker = ply
		projectile.attackingent = vehicle
		projectile.Damage = 1500
		projectile.Force = 24000
		projectile.Size = 30
		projectile.BlastRadius = 450
		projectile.BlastDamage = 4500
		projectile.DeflectAng = 25
		projectile.BlastEffect = "simfphys_hce_snow_expl"
		projectile.MuzzleVelocity = 240
	
	HCS.FirePhysProjectile( projectile ) -- Instead of simfphys. or whatever, it now uses HCS., which means our projectile will be used.
end
```

***
Defining tank tracks -
Thanks to this being an Arctics Vehicle Extensions fork, there's an efficient method for defining tank treads that doesn't rely on bones. It's a scrolling texture.
Luckily, It's the easiest to do as you don't need to define a whole new hook for it.
Below defines how it works.
```
HALO = HALO or {} -- Required

HALO.VehicleSettings = HALO.VehicleSettings or {} -- Required

HALO.VehicleSettings["hrscorpionsnow"] = { -- Defines what to look for in the weaponry code.
	TrackID = "hrscorpionsnow", -- Defines which track textures to use.
	TrackTexture = "snowysnowtime/halo/hr/sc/treads", -- Base texture
	TrackNormal = "snowysnowtime/halo/hr/sc/tread_n", -- Normal
	TrackDiv = 100,
	TrackMult = 0.1,
	LeftTrackSubMatIndex = 13, -- the submaterial index the track is on
	RightTrackSubMatIndex = 12, -- the submaterial index the track is on
}
```
You'll need separate materials for the two sides of tracks. Otherwise, apply this code here and in your weapon code for it to work.
Weapon code
```
function simfphys.weapon:Initialize( vehicle )
	net.Start( "halo_misc_register_tank" ) -- Forked AVX net.
		net.WriteEntity( vehicle ) -- Its a vehicle.
		net.WriteString( "hcescorpionsnow" ) -- Defines the trackID
	net.Broadcast() -- Broadcasted, now it'll appear for the user.
	local data = {}
	data.Attachment = "muzzle"
	data.Direction = Vector(0,0,0)
	data.Attach_Start_Left = "muzzle"
	data.Attach_Start_Right = "muzzle"
	data.Type = 1
	
	simfphys.RegisterCrosshair( vehicle:GetDriverSeat(), { Attachment = "muzzle", Type = 2 } )
	simfphys.RegisterCamera( vehicle:GetDriverSeat(), Vector(0,0,20), Vector(50,70,140), true, "turret" )
	
	if not istable( vehicle.PassengerSeats ) or not istable( vehicle.pSeat ) then return end
	simfphys.RegisterCamera( vehicle.pSeat[1], Vector(0,0,20), Vector(50,70,140), true, "turret" )
	
	for i = 2, table.Count( vehicle.pSeat ) do
		simfphys.RegisterCamera( vehicle.pSeat[ i ], Vector(0,0,0), Vector(0,0,0) )
	end
end
```
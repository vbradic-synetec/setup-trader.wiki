```
USE FXDB1_DEV;
    IF NOT EXISTS(SELECT 1 FROM [dbo].[AuthUser] WHERE [UserName] = ''UserManagerTest'')
    BEGIN
        DECLARE @AuthUserTestUserManagerID INT
        INSERT INTO [dbo].[AuthUser] ([UserName], [Password], [Email], [IsApproved], [ApplicationID]) VALUES (''UserManagerTest'', ''RkujbcxEkFGhRoXY+VSjCDvtcgz5fCeCSJeoQE2Z1hI='', ''testusermanager@synetec.co.uk'', 1, 1)
        SET @AuthUserTestUserManagerID = SCOPE_IDENTITY()

 

        INSERT INTO [dbo].[AppUser] ([Forename], [Surname], [AppUserTypeID], [AuthUserID], [IsDirector], [IPAddress], [Is2FAMember]) VALUES (''User Manager Test'', ''Synetec'', (SELECT [ID] FROM [dbo].[AppUserType] WHERE [Description] = ''Operations''), @AuthUserTestUserManagerID, 1, NULL, 1)

 

        INSERT INTO [dbo].[AuthUserRole] ([UserID], [RoleID]) VALUES (@AuthUserTestUserManagerID, (SELECT [ID] FROM [dbo].[AuthRole] WHERE [Description] = ''Director''))
        INSERT INTO [dbo].[AuthUserRole] ([UserID], [RoleID]) VALUES (@AuthUserTestUserManagerID, (SELECT [ID] FROM [dbo].[AuthRole] WHERE [Description] = ''2FAMember''))

        DECLARE @UserManagerRoleID INT
        SELECT @UserManagerRoleID = [ID] FROM [dbo].[AuthRole] WHERE [Description] = ''User Manager''
        IF (@UserManagerRoleID IS NOT NULL)
        BEGIN
            INSERT INTO [dbo].[AuthUserRole] ([UserID], [RoleID]) VALUES (@AuthUserTestUserManagerID, @UserManagerRoleID)
        END

        IF EXISTS (SELECT * FROM sys.columns WHERE Name = N''IsUserManager'' AND Object_ID = Object_ID(N''AppUser''))
        BEGIN
            EXEC(''UPDATE [dbo].[AppUser] SET [IsUserManager] = 1 WHERE [Forename] = ''''User Manager Test'''' AND [Surname] = ''''Synetec'''' '')
        END
    END
```


```
print ''
    print '---------------------------------------------------------------------------------'
    print 'Removing IP address restrictions for support@synetec.co.uk user'

 

    update appU 
    set
       IPAddress = null
    from
        dbo.AppUser appU join
        dbo.AuthUser authU on appU.AuthUserID = authU.ID join
        dbo.AuthApplication authA on authU.ApplicationID = authA.ID
    where
        authU.UserName = 'support@synetec.co.uk' and 
        authA.Description = 'ArgentexTrader'

 


    print ''
    print '---------------------------------------------------------------------------------'
    print 'Removing IP address restrictions for test@synetec.co.uk user'

 

    update appU 
    set
       IPAddress = null
    from
        dbo.AppUser appU join
        dbo.AuthUser authU on appU.AuthUserID = authU.ID join
        dbo.AuthApplication authA on authU.ApplicationID = authA.ID
    where
        authU.UserName = 'test@synetec.co.uk' and 
        authA.Description = 'ArgentexTrader'        

 


    print ''
    print '---------------------------------------------------------------------------------'
    print 'Add Synetec IP address to the list of Argentex IPv4 addresses'

    IF NOT EXISTS (SELECT [ID]
        FROM [dbo].[AppSetting]
        WHERE SettingKey = 'ArgentexIPv4Addresses')
    BEGIN
        INSERT INTO [dbo].[AppSetting] (SettingKey,    SettingValue)
        VALUES ('ArgentexIPv4Addresses', '10.46.157.34;')
    END
    ELSE
    BEGIN
        update dbo.AppSetting
        set SettingValue = '10.46.157.34;'
        where SettingKey = 'ArgentexIPv4Addresses'
    END

 

    print ''
    print '---------------------------------------------------------------------------------'
    print 'Update password to Abcd1234 and expiracy for testing users'

 

    update 
        [dbo].[AuthUser]
    set
        [Password] = '5jwDPk3RQhM0m8SpXZU8NCz0DgL6VKjQoZSUA/xciwA='
        , [LastPasswordChangeDate] = '2099-01-01'
    where
        [UserName] = 'test@synetec.co.uk' OR
        [UserName] = 'support@synetec.co.uk' OR
        [UserName] = 'usermanagertest'        

 

    print ''
    print '---------------------------------------------------------------------------------'
    print 'Update EMIR and ARM AppSetting values for Test Environment'

 

    UPDATE [dbo].[AppSetting]
        SET [SettingValue] = 'false' 
        WHERE [SettingKey] = 'EMIR_DTCC_LiveMode_Enabled'

 

    UPDATE [dbo].[AppSetting]
        SET [SettingValue] = 'false' 
        WHERE [SettingKey] = 'ERMI_LiveMode_Enabled'

    UPDATE [dbo].[AppSetting]
        SET [SettingValue] = 'false' 
        WHERE [SettingKey] = 'ARM_LiveMode_Enabled'

 

    UPDATE [dbo].[AppSetting]
        SET [SettingValue] = 1
        WHERE [SettingKey] = 'EMIR_ReportUploadedFilenameSuffix'

 

    UPDATE [dbo].[AppSetting]
        SET [SettingValue] = 'C:\Program Files (x86)\Synetec\EMIRReporting TEST\PlugIns\EMIRReporting\ReferencedAssemblies\PGPEncryptionKeys\PGP_EMIR_BTRL_UAT_public_key.gpg'
        WHERE [SettingKey] = 'EMIR_EncryptPublicKeyPath'

 

    UPDATE [dbo].[AppSetting]
        SET [SettingValue] = 'C:\Program Files (x86)\Synetec\EMIRReporting TEST\PlugIns\EMIRReporting\ReferencedAssemblies\PGPEncryptionKeys\PGP_EMIR_ArgentexDecryptPrivateKey.asc'
        WHERE [SettingKey] = 'EMIR_DecryptPrivateKeyPath'

 

    UPDATE [dbo].[AppSetting]
        SET [SettingValue] = 'C0mpl1anceR3porting$ynetec'
        WHERE [SettingKey] = 'EMIR_DecryptPasswordKey'

 

    UPDATE [dbo].[AppSetting]
        SET [SettingValue] = '\ReferencedAssemblies\Certificates\ARM_ArgentexSSHPrivateKey.ppk'
        WHERE [SettingKey] = 'ARM_SshPrivateKeyPath'

 

    UPDATE [dbo].[AppSetting]
        SET [SettingValue] = 'ARMComplReportingforArgentexby$ynetec'
        WHERE [SettingKey] = 'ARM_PrivateKeyPassphrase'

 

    UPDATE [dbo].[AppSetting]
        SET [SettingValue] = 'bfmrrb-sftp.bloomberg.com'
        WHERE [SettingKey] = 'ARM_HostName'    

 

    UPDATE [dbo].[AppSetting]
        SET [SettingValue] = 'http://test.fxdb-synetec-fix-bbg.synetec.co.uk/api/fix/tradecapturereport'
        WHERE [SettingKey] = 'SynetecFixTradeCaptureReportUrl'

 

    UPDATE [dbo].[AppSetting]
        SET [SettingValue] = 'http://test.fxdb-synetec-fix-bbg.synetec.co.uk/api/fix/optioncapturereport'
        WHERE [SettingKey] = 'SynetecFixOptionCaptureReportUrl'

 

    print ''
    print '---------------------------------------------------------------------------------'
    print 'Update FIX AppSetting values for Test Environment'

 

    UPDATE [dbo].[AppSetting] SET [SettingValue] = 'http://localhost:5557'
        WHERE [SettingKey] = 'SynetecFixBaseApiUrl'

 

    UPDATE [dbo].[AppSetting]
        SET [SettingValue] = 'true'
        WHERE [SettingKey] = 'SynetecFixQuoteEnabled'

 

    print ''
    print '---------------------------------------------------------------------------------'
    print 'Update Core Api AppSetting values for Test Environment'

 

    -- BEGIN Temporary measure for old backups from New UAT
    declare @temp_newUrl varchar(100) = 'http://test.fxdb-core-api.synetec.co.uk' -- Internal Test Core Api URL
    declare @temp_oldUrl varchar(100) = 'https://test-fxdb-core-api.ag-fx.com' -- New UAT Core Api URL

    update [dbo].[AppSetting]
        set [SettingValue] = REPLACE(SettingValue, @temp_oldUrl, @temp_newUrl)
        where SettingValue like @temp_oldUrl + '%'
    -- END Temporary measure for old backups from New UAT

 

    declare @newUrl varchar(100) = 'http://test.fxdb-core-api.synetec.co.uk' -- Internal Test Core Api URL
    declare @oldUrl varchar(100) = 'http://localhost:8015' --'fxdb-core-api.ag-fx.com' -- Production Core Api URL

    UPDATE [dbo].[AppSetting]
        SET [SettingValue] = REPLACE(SettingValue, @oldUrl, @newUrl)
        WHERE SettingValue like @oldUrl + '%'
```
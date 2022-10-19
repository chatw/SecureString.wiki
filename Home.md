private static SecureString ToSecureString(string planString)
        {
            SecureString secureString = new SecureString();

            foreach (var c in planString.ToCharArray())
            {
                secureString.AppendChar(c);
            }
            secureString.MakeReadOnly();
            return secureString;
        }
```java


    /**
     * Method to join a VGC (private group) room.
     *
     * @param nickname The default nickname (i.e MSISDN) to be used when joining the room.
     * @param groupJid the name of the room in the form "roomName@service", where "service" is
     *                 the hostname at which the
     *                 multi-user chat service is running. Make sure to provide a valid JID.
     */
    public void joinRoom(String nickname, String groupJid){ }

    /**
     * Method to leave a group
     *
     * @param groupJID  The jid of the group the user wishes to leave.
     */
    public void leaveRoom(String groupJID) throws RemoteException { }

    /**
     * Method to send a message to a vgc group.
     *
     * @param packetId     The packet id to be used in the message. Usually you should pass
     *                     null here. But for the purpose of resending the same message, you
     *                     can pass the id of the said message.
     * @param body         The body or message content of an XMPP message.
     * @param groupJid     The jid of the receiving vgc group.
     * @param senderMsisdn The msisdn of the sender (logged in user). If null, no msisdn will be
     *                     inserted.
     * @param senderName   The name of the sender (logged in user). If null, no name will be
     *                     inserted.
     * @return Message          The actual Message that was sent.
     */
    public Message sendMessage(String packetId, String groupJid, String body, String senderMsisdn,
                               String senderName){  }

    /**
     * Method to send an anonymous message to a group
     *
     *@param packetId    The packet id to be used in the message. Usually you should pass
     *                    null here. But for the purpose of resending the same message, you
     *                    can pass the id of the said message.
     * @param body        The body of the message to be sent
     * @param groupJid    The jid of the receiving vgc group.
     * @param nickname    The nickname used in doing the anonymous message
     */
    public Message sendMessageAnonymously(String packetId, String groupJid, String body,String nickname){ }

    /**
     * Method to check if user is a member of a group
     *
     * @param groupJid  The jid of the vgc group to be queried.
     * @return true if joined. false otherwise
     */
    public boolean isJoined(String groupJid) { }

    /**
     * Method to get joined rooms.
     * @Return List<String> of joined rooms.
     */
    public List<String> getJoinedRooms(){ }


    /**
     * Method to create a vgc group.
     *
     * @param groupJid      The jid to be used for room creation (non descriptive, UUID).
     * @param roomName      The name of the group to be used.
     * @return null if room is successfully created. Exact error spiel if failed.
     */
    public String createRoom(String groupJid, String roomName, String username){ }

    /**
     * Method to automatically join room when an invitation is received. Use the other
     * addInvitationListener to use your own listener
     *
     * @param username Username not jid of the user.
     */
    public void addInvitationListener(final String username)  { }

    /**
     * Method to send group message with sticker
     *
     * @param packetId     The packet id to be used in the message. Usually you should pass
     *                     null here. But for the purpose of resending the same message, you
     *                     can pass the id of the said message.
     * @param body         The body or message content of an XMPP message.
     * @param groupJid     The jid of the vgc group that will receive the message.
     * @param senderMsisdn The msisdn of the sender (logged in user). If null, no msisdn will be
     *                     inserted.
     * @param senderName   The name of the sender (logged in user). If null, no name will be
     *                     inserted.
     * @return Message          The actual Message that was sent.
     */
    public Message sendSticker(String packetId, String body, String groupJid, String senderMsisdn,
                               String senderName) {  }

    /**
     * Message to send an anonymous message with sticker to a group.
     *
     * @param packetId    The packet id to be assigned in the message stanza. If this is null,
     *                    a new packet id will be generated else, the passed value is used and
     *                    will be treated as resending the message
     * @param body        Body should contain the sticker ID
     * @param groupJid    The jid of the group the will receive the message.
     * @param nickname    The nickname to be used when sending the message ("alias").
     * @return Message    The actual Message that was sent.
     */
    public Message sendStickerAnonymously(String packetId, String body, String groupJid,String nickname){ }

    /**
     * Method to send a group message with image attachment
     *
     * @param packetId      The packet id to be assigned in the message stanza. If this is null,
     *                      a new packet id will be generated else, the passed value is used and
     *                      will be treated as resending the message
     * @param attachmentUrl The url to be inserted in the message, inwhich the receiver can
     *                      download the image
     * @param localUrl      The local url of the image attached. This is needed for the base 64
     *                      thumbnail generation
     *                      of the image which will be embedded in the message as well.
     * @param mimeType      The image type of the attachment.
     * @param groupJID         The real JID of the recipient (+MSISDN@babbleim.com)
     * @param senderMsisdn  The msisdn of the sender (logged in user). If null, no msisdn will be
     *                      inserted.
     * @param senderName    The name of the sender (logged in user). If null, no name will be
     *                      inserted.
     * @return Message          The actual Message that was sent.
     */
    public Message sendImageAttachment(String packetId, String attachmentUrl,
                                       String localUrl, String groupJID, String mimeType,
                                       String senderMsisdn, String senderName) {}

    /**
     * *
     * Method to send an anonymous  vgc message with image attachment
     *
     * @param packetId      The packet id to be assigned in the message stanza. If this is null,
     *                      a new packet id will be generated else, the passed value is used and
     *                      will be treated as resending the message
     * @param attachmentUrl The url to be inserted in the message, inwhich the receiver can
     *                      download the image
     * @param localUrl      The local url of the image attached. This is needed for the base 64
     *                      thumbnail generation
     *                      of the image which will be embedded in the mes
     * @param groupJid      the jid of the vgc group that will receive the message.
     * @param nickname      The nickname or "alias" to be used when sending the message
     * @return Message      The actual Message that was sent.
     */
    public Message sendImageAttachmentAnonymously(String packetId, String attachmentUrl,
                                                  String localUrl, String groupJid, String mimeType,
                                               String nickname) {}
    /**
     *  Method to send a type vgc message  with audio from the actual IMMessageManager
     *
     * @param packetId      The packet id to be assigned in the message stanza. If this is null,
     *                      a new packet id will be generated else, the passed value is used and
     *                      will be treated as resending the message
     * @param attachmentUrl The url to be included in the message stanza, inwhich the receiving
     *                      party can download the audio attachment.
     * @param groupJid       The jid of the receiving party.
     * @param mimeType
     * @param senderMsisdn  The msisdn of the sender (logged in user). If null, no msisdn will be
     *                      inserted.
     * @param senderName    The name of the sender (logged in user). If null, no name will be
     *                      inserted.
     * @return Message          The actual Message that was sent.
     */
    public Message sendAudioAttachment(String packetId, String attachmentUrl,
                                       String groupJid, String mimeType,
                                       String senderMsisdn, String senderName) { }

    /**
     * Method to send anonymous group message with audio attachment
     *
     * @param packetId      The packet id to be assigned in the message stanza. If this is null,
     *                      a new packet id will be generated else, the passed value is used and
     *                      will be treated as resending the message
     * @param attachmentUrl The remote url of the uploaded image, that is to be attached in the
     *                      form field of the message stanza
     * @param groupJid      The jid of the group what will receive the message.
     *                      and ConversationsTable
     * @param nickname
     * @return Message      The actual Message that was sent.
     */
    public Message sendAudioAttachmentAnonymously(String packetId, String attachmentUrl,
                                                  String groupJid, String mimeType,String nickname) {  }

    /**
     *  Method to send a type vgc message  with VCF file contact
     *
     * @param packetId     The packet id to be assigned in the message stanza. If this is null,
     *                     a new packet id will be generated else, the passed value is used and
     *                     will be treated as resending the message
     * @param groupJid        The real JID of the recipient (+MSISDN@babbleim.com)
     * @param senderMsisdn The msisdn of the sender (logged in user). If null, no msisdn will be
     *                     inserted.
     * @param senderName   The name of the sender (logged in user). If null, no name will be
     *                     inserted.
     * @return Message          The actual Message that was sent.
     */
    public Message sendVCFAttachment(String packetId, String body, String groupJid,
                                     String senderMsisdn, String senderName){ }


    /**
     * Method to send a anonymouse vgc message with VCF Contact File attachment.
     * IMMessageManager
     *
     * @param packetId    The packet id to be assigned in the message stanza. If this is null,
     *                    a new packet id will be generated else, the passed value is used and
     *                    will be treated as resending the message
     * @param body        Empty *double check
     * @param groupJid i.e secret_chat&MSISDN@babbleim.com or secret_chat#MSISDN@babbleim.com
     *                    this will be parsed to get the real JID: MSISDN@babbleim.com,
     *                    but will use the original value as JID when inserting in MessagesTable
     *                    and ConversationsTable
     * @param nickname
     * @return Message          The actual Message that was sent.
     */
    public Message sendVCFAttachmentAnonymously(String packetId, String body,
                                             String groupJid, String nickname){ }

    /**
     * Method to send group message with location
     *
     * @param packetId     The packet id to be assigned in the message stanza. If this is null,
     *                     a new packet id will be generated else, the passed value is used and
     *                     will be treated as resending the message
     * @param body         Should contain the lat,long of the location to be sent.
     * @param groupJid        The real JID of the recipient (+MSISDN@babbleim.com)
     * @param senderMsisdn The msisdn of the sender (logged in user). If null, no msisdn will be
     *                     inserted.
     * @param senderName   The name of the sender (logged in user). If null, no name will be
     *                     inserted.
     * @return Message          The actual Message that was sent.
     */
    public Message sendLocationAttachment(String packetId, String body, String groupJid,
                                          String senderMsisdn, String senderName){ }

    /**
     * Method to send anonymous group message with location
     *
     * @param packetId    The packet id to be assigned in the message stanza. If this is null,
     *                    a new packet id will be generated else, the passed value is used and
     *                    will be treated as resending the message
     * @param body        The message body should be a String containing the lat,
     *                    long of the location
     * @param groupJid    The jid of the receiving vgc group.
     * @param nickname    The nickname to be used when sending the anonymous message.
     * @return Message    The actual Message that was sent.
     */
    public Message sendLocationAttachmentAnonymously(String packetId, String body,
                                                  String groupJid, String nickname){ }

    /**
     * Method to get the owner of a group.
     * @param groupJid
     * @return
     * @throws RemoteException
     */
    public List<Affiliate> getOwner(String groupJid)
            throws RemoteException { }

    /**
     * Method to get the disco items of a vgc group. Used for querying members of a group
     * The result will return disco items with affiliations (owner, member) and other info.
     *
     * @param groupJid      The jid of the vgc group to be queried.
     * @return List<DiscoverItems.Item> members of the group.
     */
    public List<DiscoverItems.Item> getRoomItems(String groupJid){ }

    /**
     * Method to query info of a vgc group (i.e subject or name of group).
     * @param groupJid  The jid of the vgc group to be queried.
     * @return RoomInfo
     */
    public RoomInfo getRoomInfo(String groupJid){  }

    /**
     * Method to invite or set participants of a group
     * @param groupJID
     * @param userName
     * @return null if successful and no error. Error if failed to invite.
     * @throws RemoteException
     */
    public MUCAdmin inviteUsers(String groupJID, String[] userName)
            throws RemoteException { }


    /**
     * Method to remove user in a group
     * @param group_jid
     * @param jid
     * @return true if user has been successfully removed.
     * @throws RemoteException
     */
    public boolean kickUser(String group_jid, String jid)
            throws RemoteException { }

    /**
     * Method to change subject of a VGC group.
     * @param groupJID
     * @param subject
     * @return true if group's subject has been successfully changed.
     */
    public boolean changeSubject(String groupJID, String subject) throws RemoteException{ }

    /**
     * Return the subject or name of vgc group
     * @param groupJID
     * @return Name of the group. Null if error or not found
     * @throws RemoteException
     */
    public String getRoomSubject(String groupJID) throws RemoteException { }

    /**
     * Method to insert SSO profile details in message stanza
     *
     * @param message The Message to be modified.
     * @param msisdn  The msisdn to be inserted. If value is null, no msisdn will be placed.
     * @param name    The name to be inserted (i.e "SSOFirstName SSOLastName"). If value is null no
     *                name will be placed.
     */
    private void insertMsisdnAndName(Message message, String msisdn, String
            name) { }

```
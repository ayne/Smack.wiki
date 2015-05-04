```java
 /**
     * Method to send message of type "chat" to a contact. (P2P)
     *
     * @param packetId     The packet id to be used in the message. Usually you should pass
     *                     null here. But for the purpose of resending the same message, you
     *                     can pass the id of the said message.
     * @param body         The body or message content of an XMPP message.
     * @param toJid        The jid of the receiving party.
     * @param senderMsisdn The msisdn of the sender (logged in user). If null, no msisdn will be
     *                     inserted.
     * @param senderName   The name of the sender (logged in user). If null, no name will be
     *                     inserted.
     * @return Message          The actual Message that was sent.
     */
    public Message sendMessage(String packetId, String body, String toJid, String senderMsisdn,
                               String senderName) {  }

    /**
     * Method to send an IP to CS message via XMPP
     *
     * @param packetId   The packet id to be used in the message. Usually you should pass
     *                   null here. But for the purpose of resending the same message, you
     *                   can pass the id of the said message.
     * @param body       The body or message content of an XMPP message.
     * @param toJid      The jid of the receiving party.
     * @param imCsSuffix
     * @return Message          The actual Message that was sent.
     */
    public Message sendIpToCsSms(String packetId, String body, String toJid, String imCsSuffix) { }

    /**
     * Method to send a type secret_chat message
     *
     * @param packetId    The packet id to be used in the message. Usually you should pass
     *                    null here. But for the purpose of resending the same message, you
     *                    can pass the id of the said message.
     * @param body        The body of the message to be sent
     * @param toAnonymous jid i.e secret_chat&MSISDN@babbleim.com or secret_chat#MSISDN@babbleim.com
     *                    this will be parsed to get the real JID: MSISDN@babbleim.com,
     *                    but will use the original value as JID when inserting in MessagesTable
     *                    and ConversationsTable
     * @param nickname    The nickname used in doing the anonymous message
     * @return Message    The actual message that was sent.
     */
    public Message sendMessageAnonymously(String packetId, String body,
                                          String toAnonymous, String nickname) {  }

    /**
     * This method send a message of type secret. Not secret_chat. This differs from a secret_chat
     * because the message is not anonymous. And is also different from normal chat because this
     * message will disappear
     *
     * @param body  The body of the message to be sent
     * @param toJid The jid of the user that will receive the secret message
     * @return Message        The actual Message that was sent.
     */
    public Message sendSecretMessage(String body, String toJid) { }

    /**
     * This method send a message of type secret with image. Not secret_chat. This differs from a
     * secret_chat
     * because the message is not anonymous. And is also different from normal chat because this
     * message
     * will disappear
     * @param packetId      Could be null. But usually has value since message with image is usually
     *                      displayed in listviews alreasy before completion of the upload.
     * @param toJid         The real JID to be set as "to" in message packet.
     * @param attachmentUrl The url to be inserted in the message, inwhich the receiver can
     *                      download the image
     * @param localUrl      The local url of the image attached. This is needed for the base 64
     *                      thumbnail generation
     *                      of the image which will be embedded in the message as well.
     * @param mimeType      The image type of the attachment.
     * @return Message          The actual Message that was sent.
     */
    public Message sendSecretImage(String packetId, String attachmentUrl,
                                   String localUrl, String toJid, String mimeType) { }

    /**
     * This method send a message of type secret with sticker. Not secret_chat. This differs from a
     * secret_chat
     * because the message is not anonymous. And is also different from normal chat because this
     * message will disappear
     *
     * @param packetId The packet id to be used in the message. Usually you should pass
     *                 null here. But for the purpose of resending the same message, you
     *                 can pass the id of the said message.
     * @param toJid    The real JID to be set as "to" in message packet and to be inserted in the db
     * @param body     The sticker id to be sent. it is sent as a body of a message.
     * @return Message         The actual Message that was sent.
     */
    public Message sendSecretSticker(String packetId, String body, String toJid) throws
            RemoteException { }

    /**
     * Method to send a secret message with location
     *
     * @param body  The lat lng of the location which is sent as a body of a message.
     * @param toJid The real JID to be set as "to" of the message stanza.
     * @return Message  The actual Message that was sent.
     */
   public Message sendSecretLocationAttachment(String body, String toJid){}

    /**
     * Method to send secret message with audio
     *@param packetId      Could be null. But usually has value since message with image is usually
     *                      displayed in listviews alreasy before completion of the upload.
     * @param attachmentUrl The url to be included in the message stanza, inwhich the receiving
     *                      party can download the audio attachment.
     * @param toJid         The jid of the receiving party.
     * @param mimeType
     * @return Message         The actual Message that was sent.
     */
    public Message sendSecretAudioAttachment(String packetId, String attachmentUrl, String toJid,
                                             String mimeType) {  }

    /**
     * Method to send a type chat message  with image attachment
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
     * @param toJid         The real JID of the recipient (+MSISDN@babbleim.com)
     * @param senderMsisdn  The msisdn of the sender (logged in user). If null, no msisdn will be
     *                      inserted.
     * @param senderName    The name of the sender (logged in user). If null, no name will be
     *                      inserted.
     * @return Message          The actual Message that was sent.
     */
    public Message sendImageAttachment(String packetId, String attachmentUrl,
                                       String localUrl, String toJid,
                                       String mimeType, String senderMsisdn, String senderName) { }


    /**
     * Method to send an anonymous message with image attachment
     *
     * @param packetId      The packet id to be assigned in the message stanza. If this is null,
     *                      a new packet id will be generated else, the passed value is used and
     *                      will be treated as resending the message
     * @param attachmentUrl The url to be inserted in the message, inwhich the receiver can
     *                      download the image
     * @param localUrl      The local url of the image attached. This is needed for the base 64
     *                      thumbnail generation
     *                      of the image which will be embedded in the mes
     * @param toAnonymous   i.e secret_chat&MSISDN@babbleim.com or secret_chat#MSISDN@babbleim.com
     *                      this will be parsed to get the real JID: MSISDN@babbleim.com,
     *                      but will use the original value as JID when inserting in MessagesTable
     *                      and ConversationsTable
     * @param nickname      The nickname or "alias" to be used when sending the message
     * @return Message      The actual Message that was sent.
     */
    public Message sendImageAttachmentAnonymously(String packetId,
                                                  String attachmentUrl, String localUrl,
                                                  String toAnonymous,
                                                  String mimeType, String nickname) { }

    /**
     * Method to send a type chat message  with audio recording
     *
     * @param packetId      The packet id to be assigned in the message stanza. If this is null,
     *                      a new packet id will be generated else, the passed value is used and
     *                      will be treated as resending the message
     * @param attachmentUrl The url to be included in the message stanza, inwhich the receiving
     *                      party can download the audio attachment.
     * @param toJid         The jid of the receiving party.
     * @param mimeType
     * @param senderMsisdn  The msisdn of the sender (logged in user). If null, no msisdn will be
     *                      inserted.
     * @param senderName    The name of the sender (logged in user). If null, no name will be
     *                      inserted.
     * @return Message          The actual Message that was sent.
     */
    public Message sendAudioAttachment(String packetId, String attachmentUrl, String toJid,
                                       String mimeType, String senderMsisdn, String senderName) {}


    /**
     * Method to send a type secret_chat message with audio recording.
     *
     * @param packetId      The packet id to be assigned in the message stanza. If this is null,
     *                      a new packet id will be generated else, the passed value is used and
     *                      will be treated as resending the message
     * @param attachmentUrl The remote url of the uploaded image, that is to be attached in the
     *                      form field of the message stanza
     * @param toAnonymous   i.e secret_chat&MSISDN@babbleim.com or secret_chat#MSISDN@babbleim.com
     *                      this will be parsed to get the real JID: MSISDN@babbleim.com,
     *                      but will use the original value as JID when inserting in MessagesTable
     *                      and ConversationsTable
     * @param nickname
     * @return Message      The actual Message that was sent.
     */
    public Message sendAudioAttachmentAnonymously(String packetId,
                                                  String attachmentUrl,
                                                  String toAnonymous,
                                                  String mimeType, String nickname) { }

    /**
     * Method to send a type chat message  with location
     *
     * @param packetId     The packet id to be assigned in the message stanza. If this is null,
     *                     a new packet id will be generated else, the passed value is used and
     *                     will be treated as resending the message
     * @param body         Should contain the lat,long of the location to be sent.
     * @param toJid        The real JID of the recipient (+MSISDN@babbleim.com)
     * @param senderMsisdn The msisdn of the sender (logged in user). If null, no msisdn will be
     *                     inserted.
     * @param senderName   The name of the sender (logged in user). If null, no name will be
     *                     inserted.
     * @return Message          The actual Message that was sent.
     */
    public Message sendLocationAttachment(String packetId, String body, String toJid, String
            senderMsisdn,
                                          String senderName) { }

    /**
     * Method to send a type secret_chat message with location
     *
     * @param packetId    The packet id to be assigned in the message stanza. If this is null,
     *                    a new packet id will be generated else, the passed value is used and
     *                    will be treated as resending the message
     * @param body        The message body should be a String containing the lat,
     *                    long of the location
     * @param toAnonymous i.e secret_chat&MSISDN@babbleim.com or secret_chat#MSISDN@babbleim.com
     *                    this will be parsed to get the real JID: MSISDN@babbleim.com,
     *                    but will use the original value as JID when inserting in MessagesTable
     *                    and ConversationsTable
     * @param nickname     The nickname to be used when sending the anonymous message.
     * @return Message      The actual Message that was sent.
     */
    public Message sendLocationAttachmentAnonymously(String packetId, String body,
                                                     String toAnonymous, String nickname) { }

    /**
     * Method to send a type chat message  with VCF file contact
     *
     * @param packetId     The packet id to be assigned in the message stanza. If this is null,
     *                     a new packet id will be generated else, the passed value is used and
     *                     will be treated as resending the message
     * @param toJid        The real JID of the recipient (+MSISDN@babbleim.com)
     * @param senderMsisdn The msisdn of the sender (logged in user). If null, no msisdn will be
     *                     inserted.
     * @param senderName   The name of the sender (logged in user). If null, no name will be
     *                     inserted.
     * @return Message          The actual Message that was sent.
     */
    public Message sendVCFAttachment(String packetId, String body, String toJid, String
            senderMsisdn,
                                     String senderName) { }

    /**
     * method to send a type secret message  with VCF file contact
     *
     * @param toJid        The real JID of the recipient (+MSISDN@babbleim.com)
     * @return Message          The actual Message that was sent.
     */
    public Message sendSecretVCFAttachment(String body, String toJid) { }

    /**
     * Method to send a type secret_chat message with vcf file contact
     *
     * @param packetId    The packet id to be assigned in the message stanza. If this is null,
     *                    a new packet id will be generated else, the passed value is used and
     *                    will be treated as resending the message
     * @param body        Empty *double check
     * @param toAnonymous i.e secret_chat&MSISDN@babbleim.com or secret_chat#MSISDN@babbleim.com
     *                    this will be parsed to get the real JID: MSISDN@babbleim.com,
     *                    but will use the original value as JID when inserting in MessagesTable
     *                    and ConversationsTable
     * @param nickname
     * @return Message          The actual Message that was sent.
     */
    public Message sendVCFAttachmentAnonymously(String packetId, String body,
                                                String toAnonymous, String nickname) { }

    /**
     * Method to send chat state (i.e composing or paused)
     *
     * @param toJid     The jid of the receiving party that will receive the chat state.
     * @param nickname  The nickname to be used when chat state is anonymous. null if normal
     *                  chat message.
     * @param chatState int value 1 for CHAT_STATE_COMPOSING, 2 for CHAT_STATE_PAUSED
     * @throws RemoteException
     */
    public void sendChatState(String toJid, String nickname, int chatState)
            throws RemoteException { }

    /**
     * Method to send a "di" displayed receipt of a message
     *
     * @param toJid The jid that will receive the "di"
     * @param id    The stanza id of the message that was displayed.
     */
    public void sendDisplayedNotification(String toJid, String id) { }


    /**
     * Method to send a message of type chat with sticker.
     *
     * @param packetId     The packet id to be used in the message. Usually you should pass
     *                     null here. But for the purpose of resending the same message, you
     *                     can pass the id of the said message.
     * @param body         The body or message content of an XMPP message.
     * @param toJid        The jid of the receiving party.
     * @param senderMsisdn The msisdn of the sender (logged in user). If null, no msisdn will be
     *                     inserted.
     * @param senderName   The name of the sender (logged in user). If null, no name will be
     *                     inserted.
     * @return Message          The actual Message that was sent.
     */
    public Message sendSticker(String packetId, String body, String toJid, String senderMsisdn,
                               String senderName) { }


    /**
     * method to send a type secret_chat message with vcf file contact
     *
     * @param packetId    The packet id to be assigned in the message stanza. If this is null,
     *                    a new packet id will be generated else, the passed value is used and
     *                    will be treated as resending the message
     * @param body        Body should contain the sticker ID
     * @param toAnonymous i.e secret_chat&MSISDN@babbleim.com or secret_chat#MSISDN@babbleim.com
     *                    this will be parsed to get the real JID: MSISDN@babbleim.com,
     *                    but will use the original value as JID when inserting in MessagesTable
     *                    and ConversationsTable
     * @param nickname     The nickname to be used when sending the message ("alias").
     * @return Message      The actual Message that was sent.
     */
    public Message sendStickerAnonymously(String packetId, String body, String toAnonymous, String
            nickname) { }

    /**
     * Method to insert SSO profile details in message stanza
     *
     * @param message The Message to be modified.
     * @param msisdn  The msisdn to be inserted. If value is null, no msisdn will be placed.
     * @param name    The name to be inserted (i.e "SSOFirstName SSOLastName"). If value is null no
     *                name will be placed.
     */
    private void insertMsisdnAndName(Message message, String msisdn, String
            name) {}
```
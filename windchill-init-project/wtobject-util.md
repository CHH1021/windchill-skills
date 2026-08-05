# WTObjectUtil.java 模板

生成路径：`src/ext/{company}/common/utils/WTObjectUtil.java`  
替换 `{company}`。本模板已去掉对其他客制类的依赖（可独立编译；需 Hutool）。

```java
package ext.{company}.common.utils;

import cn.hutool.core.collection.CollUtil;
import cn.hutool.core.lang.Console;
import cn.hutool.core.util.ObjectUtil;
import cn.hutool.core.util.StrUtil;
import com.ptc.core.components.util.OidHelper;
import com.ptc.windchill.enterprise.templateutil.ActionValidator;
import wt.change2.*;
import wt.doc.WTDocument;
import wt.enterprise.Master;
import wt.enterprise.RevisionControlled;
import wt.epm.EPMDocument;
import wt.fc.*;
import wt.folder.Folder;
import wt.folder.FolderEntry;
import wt.folder.FolderHelper;
import wt.httpgw.URLFactory;
import wt.inf.container.WTContainer;
import wt.inf.container.WTContainerRef;
import wt.lifecycle.LifeCycleHelper;
import wt.lifecycle.LifeCycleManaged;
import wt.lifecycle.LifeCycleTemplateReference;
import wt.lifecycle.State;
import wt.maturity.PromotionNotice;
import wt.org.WTUser;
import wt.part.QuantityUnit;
import wt.part.WTPart;
import wt.part.WTPartMaster;
import wt.part.WTPartMasterIdentity;
import wt.session.SessionHelper;
import wt.session.SessionServerHelper;
import wt.type.TypedUtility;
import wt.util.WTException;
import wt.util.WTPropertyVetoException;
import wt.util.WTRuntimeException;
import wt.vc.VersionControlHelper;
import wt.vc.wip.CheckoutLink;
import wt.vc.wip.WorkInProgressHelper;
import wt.vc.wip.Workable;

import java.util.HashMap;
import java.util.List;
import java.util.Set;
import java.util.Vector;
import java.util.stream.Collectors;

/**
 * 持久化对象工具类。
 */
public class WTObjectUtil {

    /**
     * 通过 oid 获取对象。
     */
    public static Persistable getObjectByOid(String oid) throws WTException {
        return getReferenceByOid(oid).getObject();
    }

    /**
     * 通过 oid 获取引用。
     */
    public static WTReference getReferenceByOid(String oid) throws WTException {
        ReferenceFactory referencefactory = new ReferenceFactory();
        return referencefactory.getReference(oid);
    }

    /**
     * 获取 oid。
     */
    public static String getOid(Persistable persistable) throws WTException {
        ReferenceFactory refFactory = new ReferenceFactory();
        return refFactory.getReferenceString(ObjectReference.newObjectReference((persistable.getPersistInfo().getObjectIdentifier())));
    }

    /**
     * 检查持久化对象是否检出。
     */
    public static boolean isCheckOut(Object obj) {
        try {
            return (obj instanceof Workable) && WorkInProgressHelper.isCheckedOut((Workable) obj);
        } catch (WTException e) {
            Console.log("判断对象是否检出异常:" + e.getMessage());
        }
        return false;
    }

    /**
     * 检出对象并返回其工作副本。
     */
    public static Workable checkout(Workable workable, String remarks) throws WTException, WTPropertyVetoException {
        if (WorkInProgressHelper.isWorkingCopy(workable)) {
            return workable;
        }
        if (WorkInProgressHelper.isCheckedOut(workable)) {
            return WorkInProgressHelper.service.workingCopyOf(workable);
        }
        if (!ActionValidator.isCheckOutValid(workable)) {
            throw new WTRuntimeException("检出失败：用户缺少对象修改权限或对象当前状态不允许检出。Object: " + workable);
        }
        Folder checkOutFolder = WorkInProgressHelper.service.getCheckoutFolder();
        CheckoutLink checkOutLink = WorkInProgressHelper.service.checkout(workable, checkOutFolder, remarks);
        Workable workingCopy = checkOutLink.getWorkingCopy();
        if (!WorkInProgressHelper.isWorkingCopy(workingCopy)) {
            workingCopy = WorkInProgressHelper.service.workingCopyOf(workingCopy);
        }
        return workingCopy;
    }

    /**
     * 检入对象。
     */
    public static Workable checkin(Workable workable, String remarks) throws WTException, WTPropertyVetoException {
        if (!WorkInProgressHelper.isWorkingCopy(workable)) {
            workable = WorkInProgressHelper.service.workingCopyOf(workable);
        }
        if (WorkInProgressHelper.isCheckedOut(workable)) {
            workable = WorkInProgressHelper.service.checkin(workable, remarks);
        }
        return workable;
    }

    /**
     * 使用管理员权限修改生命周期状态。
     */
    public static LifeCycleManaged setLifeCycleStateByAdmin(LifeCycleManaged lifeCycleManaged, State state) {
        WTUser user = null;
        try {
            user = (WTUser) SessionHelper.getPrincipal();
            SessionHelper.manager.setAdministrator();
            return LifeCycleHelper.service.setLifeCycleState(lifeCycleManaged, state);
        } catch (Exception e) {
            throw new WTRuntimeException("修改对象的生命周期状态:" + e.getMessage());
        } finally {
            try {
                if (user != null) {
                    SessionHelper.manager.setPrincipal(user.getAuthenticationName());
                }
            } catch (WTException e) {
                Console.error("切换用户失败:{}", e.getMessage());
            }
        }
    }

    /**
     * 修改生命周期模板，并设置状态。
     */
    private static LifeCycleManaged reassign(LifeCycleManaged lifeCycleManaged, LifeCycleTemplateReference lcTemplateReference, State state) {
        try {
            LifeCycleManaged reassigned = LifeCycleHelper.service.reassign(lifeCycleManaged, lcTemplateReference);
            return LifeCycleHelper.service.setLifeCycleState(reassigned, state);
        } catch (Exception e) {
            throw new RuntimeException(e);
        }
    }

    /**
     * 获取版本（大版本.小版本）。
     */
    public static String getVersion(WTObject wtObject) {
        if (!(wtObject instanceof RevisionControlled revisionControlled)) {
            return null;
        }
        return StrUtil.concat(true, revisionControlled.getVersionIdentifier().getValue()
                , ".", revisionControlled.getIterationIdentifier().getValue());
    }

    /**
     * 更改更改通告编号。
     */
    public static WTChangeOrder2 changeNumber(WTChangeOrder2 wtChangeOrder2, String newName) throws WTException {
        if (wtChangeOrder2.getName().equals(newName)) {
            return wtChangeOrder2;
        }
        Identified identified = (Identified) wtChangeOrder2.getMaster();
        WTChangeOrder2MasterIdentity masteridentity = (WTChangeOrder2MasterIdentity) identified.getIdentificationObject();
        WTUser currentuser = (WTUser) SessionHelper.manager.getPrincipal();
        try {
            SessionHelper.manager.setAdministrator();
            masteridentity.setNumber(newName);
            IdentityHelper.service.changeIdentity(identified, masteridentity);
            wtChangeOrder2 = (WTChangeOrder2) PersistenceHelper.manager.refresh(wtChangeOrder2);
        } catch (WTPropertyVetoException wpve) {
            throw new WTException(wpve);
        } finally {
            SessionHelper.manager.setPrincipal(currentuser.getAuthenticationName());
        }
        return wtChangeOrder2;
    }

    /**
     * 更改部件编号。
     */
    public static WTPart changeNumber(WTPart part, String number) throws WTException {
        return changeNumberOfPart(part, number);
    }

    public static WTPart changeNumberOfPart(WTPart part, String number) throws WTException {
        WTUser currentUser = (WTUser) SessionHelper.manager.getPrincipal();
        try {
            SessionHelper.manager.setAdministrator();
            WTPartMaster master = part.getMaster();
            WTPartMasterIdentity idobj = (WTPartMasterIdentity) master.getIdentificationObject();
            idobj.setNumber(number);
            IdentityHelper.service.changeIdentity(master, idobj);
            part = (WTPart) PersistenceHelper.manager.refresh(part);
        } catch (Exception e) {
            e.printStackTrace(System.err);
        } finally {
            SessionHelper.manager.setPrincipal(currentUser.getAuthenticationName());
        }
        return part;
    }

    /**
     * 获取所有大版本。
     */
    public static QueryResult getAllVersion(WTObject wtObject) throws WTException {
        if (!(wtObject instanceof Master master)) {
            return null;
        }
        return VersionControlHelper.service.allVersionsOf(master);
    }

    /**
     * 获取指定大版本最新对象。
     */
    public static WTObject getSpecifiedVersion(WTObject wtObject, String version) throws WTException {
        QueryResult allVersion = getAllVersion(wtObject);
        while (allVersion.hasMoreElements()) {
            RevisionControlled revisionControlled = (RevisionControlled) allVersion.nextElement();
            if (StrUtil.equals(version, revisionControlled.getVersionIdentifier().getValue())) {
                return revisionControlled;
            }
        }
        return null;
    }

    /**
     * 获取指定大版本与小版本对象。
     */
    public static WTObject getSpecifiedVersion(WTObject wtObject, String version, String iterations) throws WTException {
        if (ObjectUtil.isEmpty(wtObject) || ObjectUtil.isEmpty(version) || ObjectUtil.isEmpty(iterations)) {
            return null;
        }
        QueryResult allVersion = getAllVersion(wtObject);
        while (allVersion.hasMoreElements()) {
            RevisionControlled revisionControlled = (RevisionControlled) allVersion.nextElement();
            QueryResult queryResult = VersionControlHelper.service.iterationsOf(revisionControlled);
            while (queryResult.hasMoreElements()) {
                RevisionControlled subRevisionControlled = (RevisionControlled) queryResult.nextElement();
                if (StrUtil.equals(version, subRevisionControlled.getVersionIdentifier().getValue())
                        && StrUtil.equals(iterations, subRevisionControlled.getIterationIdentifier().getValue())) {
                    return subRevisionControlled;
                }
            }
        }
        return null;
    }

    /**
     * 获取对象类型内部名称（如 com.xxx.ExtPart）。
     */
    public static String getTypeInternalName(WTObject wtObject) {
        return TypedUtility.getTypeIdentifier(wtObject).getTypeInternalName();
    }

    /**
     * 获取对象类型内部名称集合。
     */
    public static Set<String> getTypeInternalNames(List<WTObject> wtObjectList) {
        return wtObjectList.stream()
                .map(WTObjectUtil::getTypeInternalName)
                .collect(Collectors.toSet());
    }

    /**
     * 列表内对象是否均为指定类型（按内部名称匹配）。
     */
    public static Boolean isSameType(List<WTObject> wtObjectList, String typeInternalName) {
        for (WTObject wtObject : wtObjectList) {
            if (!whetherToSpecifyType(wtObject, typeInternalName)) {
                return false;
            }
        }
        return true;
    }

    /**
     * 是否为指定类型（按类型内部名称 contains 匹配）。
     */
    public static Boolean whetherToSpecifyType(WTObject wtObject, String typeInternalName) {
        return getTypeInternalName(wtObject).contains(typeInternalName);
    }

    /**
     * 校验列表对象生命周期状态；返回不符合的编号列表。
     */
    public static List<String> isSameState(List<WTObject> wtObjectList, String... targetLifeCycleStates) {
        List<String> doNotConformNumberList = CollUtil.newArrayList();
        for (WTObject wtObject : wtObjectList) {
            String number = isSameState(wtObject, targetLifeCycleStates);
            if (number != null) {
                doNotConformNumberList.add(number);
            }
        }
        return doNotConformNumberList;
    }

    /**
     * 校验单个对象生命周期状态；符合返回 null，否则返回编号。
     */
    public static String isSameState(WTObject wtObject, String... targetLifeCycleStates) {
        String lifeCycleState = null;
        String number = null;
        if (wtObject instanceof WTDocument wtDocument) {
            number = wtDocument.getNumber();
        }
        if (wtObject instanceof WTPart wtPart) {
            number = wtPart.getNumber();
        }
        if (wtObject instanceof PromotionNotice promotionNotice) {
            number = promotionNotice.getNumber();
        }
        if (wtObject instanceof EPMDocument epmDocument) {
            number = epmDocument.getNumber();
        }
        if (wtObject instanceof LifeCycleManaged lifeCycleManaged) {
            lifeCycleState = lifeCycleManaged.getLifeCycleState().toString();
        }
        return StrUtil.equalsAny(lifeCycleState, targetLifeCycleStates) ? null : number;
    }

    /**
     * 是否指定生命周期状态。
     */
    public static Boolean _isSameState(WTObject wtObject, String... targetLifeCycleStates) {
        return StrUtil.isEmpty(WTObjectUtil.isSameState(wtObject, targetLifeCycleStates));
    }

    /**
     * 校验列表中已检出对象，返回其编号。
     */
    public static List<String> isCheckOut(List<WTObject> wtObjectList) {
        List<String> doNotConformNumberList = CollUtil.newArrayList();
        for (WTObject wtObject : wtObjectList) {
            String number = null;
            if (wtObject instanceof WTDocument wtDocument) {
                number = wtDocument.getNumber();
            }
            if (wtObject instanceof WTPart wtPart) {
                number = wtPart.getNumber();
            }
            if (WTObjectUtil.isCheckOut(wtObject)) {
                doNotConformNumberList.add(number);
            }
        }
        return doNotConformNumberList;
    }

    /**
     * 获取数量单位。
     */
    public static QuantityUnit getQuantityUnit(String unit) {
        if (StrUtil.isEmpty(unit)) {
            return null;
        }
        QuantityUnit[] quantityUnitArray = QuantityUnit.getQuantityUnitSet();
        for (QuantityUnit quantityUnit : quantityUnitArray) {
            if (unit.equalsIgnoreCase(quantityUnit.toString())) {
                return quantityUnit;
            }
        }
        return null;
    }

    public static String getObjInfoUrl(Persistable per) {
        try {
            HashMap<String, String> argMap = new HashMap<>();
            argMap.put("oid", OidHelper.getOidAsString(per));
            argMap.put("u8", "1");
            URLFactory urlFactory = new URLFactory();
            return urlFactory.getHREF("app/#ptc1/tcomp/infoPage", argMap);
        } catch (Exception e) {
            e.printStackTrace();
            throw new RuntimeException(e);
        }
    }

    /**
     * 获取对象信息页 HTML 链接。
     */
    public static String getHtmlElementA(Persistable per) {
        return StrUtil.format("<a href=\"{}\" target=\"_blank\">{}</a>", getObjInfoUrl(per), per.getIdentity());
    }

    /**
     * 删除更改任务产生的对象。
     */
    public static void deleteAfterDataFromECA(ChangeActivity2 changeTask, Changeable2 changeable) throws WTException {
        ChangeHelper2.service.unattachChangeable(changeable, changeTask, ChangeRecord2.class, AffectedActivityData.CHANGE_ACTIVITY2_ROLE);
    }

    /**
     * 批量删除更改任务产生的对象。
     */
    public static void deleteAfterDataFromECA(ChangeActivity2 changeTask, List<WTObject> list) throws WTException {
        for (WTObject wtObject : list) {
            if (wtObject instanceof Changeable2 changeable) {
                deleteAfterDataFromECA(changeTask, changeable);
            }
        }
    }

    /**
     * 删除更改任务受影响的对象。
     */
    public static void deleteBeforeDataFromECA(ChangeActivity2 changeTask, Changeable2 changeable) throws WTException {
        ChangeHelper2.service.unattachChangeable(changeable, changeTask, AffectedActivityData.class, AffectedActivityData.CHANGE_ACTIVITY2_ROLE);
    }

    /**
     * 添加更改任务产生的对象。
     */
    public static Vector addAfterDataToECA(ChangeActivity2 changeTask, List<Changeable2> list) throws WTException {
        Vector<ChangeRecord2> vector = new Vector<ChangeRecord2>();
        for (Changeable2 p : list) {
            ChangeRecord2 changeRecord = ChangeRecord2.newChangeRecord2(p, changeTask);
            vector.add(changeRecord);
        }
        return ChangeHelper2.service.saveChangeRecord(vector);
    }

    /**
     * 添加更改任务受影响的对象。
     */
    public static Vector addBeforeDataToECA(ChangeActivity2 changeTask, List<Changeable2> list) throws WTException {
        Vector<AffectedActivityData> vector = new Vector<AffectedActivityData>();
        for (Changeable2 p : list) {
            AffectedActivityData affectedActivityData = AffectedActivityData.newAffectedActivityData(p, changeTask);
            vector.add(affectedActivityData);
        }
        return ChangeHelper2.service.saveAffectedActivityData(vector);
    }

    /**
     * 将更改通告下全部更改任务的「受影响对象」同步到「产生的对象」。
     * <p>
     * 不删除已有产生对象；按 OID 去重后添加。
     */
    public static void syncAffectedToResultingForChangeOrder(WTChangeOrder2 changeOrder) throws WTException {
        if (ObjectUtil.isEmpty(changeOrder)) {
            return;
        }
        boolean access = SessionServerHelper.manager.setAccessEnforced(false);
        try {
            QueryResult changeActivities = ChangeHelper2.service.getChangeActivities(changeOrder);
            while (changeActivities.hasMoreElements()) {
                WTChangeActivity2 changeActivity = (WTChangeActivity2) changeActivities.nextElement();
                if (ObjectUtil.isEmpty(changeActivity)) {
                    continue;
                }
                Set<String> existingResultingKeys = collectChangeableLinkKeys(
                        ChangeHelper2.service.getChangeablesAfter(changeActivity));
                List<Changeable2> toAdd = CollUtil.newArrayList();
                QueryResult affected = ChangeHelper2.service.getChangeablesBefore(changeActivity);
                while (affected.hasMoreElements()) {
                    Object next = affected.nextElement();
                    if (!(next instanceof Changeable2 changeable)) {
                        continue;
                    }
                    String key = changeableLinkKey(changeable);
                    if (existingResultingKeys.contains(key)) {
                        continue;
                    }
                    toAdd.add(changeable);
                    existingResultingKeys.add(key);
                }
                if (CollUtil.isNotEmpty(toAdd)) {
                    addAfterDataToECA(changeActivity, toAdd);
                }
            }
        } finally {
            SessionServerHelper.manager.setAccessEnforced(access);
        }
    }

    private static Set<String> collectChangeableLinkKeys(QueryResult changeables) throws WTException {
        Set<String> keys = CollUtil.newHashSet();
        if (changeables == null) {
            return keys;
        }
        while (changeables.hasMoreElements()) {
            Object next = changeables.nextElement();
            if (next instanceof Changeable2 changeable) {
                keys.add(changeableLinkKey(changeable));
            }
        }
        return keys;
    }

    private static String changeableLinkKey(Changeable2 changeable) {
        return PersistenceHelper.getObjectIdentifier(changeable).getStringValue();
    }

    /**
     * 更改文件夹（不存在则创建）。
     */
    public static FolderEntry changeFolder(FolderEntry entry, WTContainer container, String folderName) throws WTException {
        WTContainerRef wtContainerRef = WTContainerRef.newWTContainerRef(container);
        Folder folder;
        try {
            folder = FolderHelper.service.getFolder(folderName, wtContainerRef);
        } catch (Exception e) {
            folder = FolderHelper.service.saveFolderPath(folderName, wtContainerRef);
            PersistenceServerHelper.manager.update(folder);
        }
        return FolderHelper.service.changeFolder(entry, folder);
    }
}
```

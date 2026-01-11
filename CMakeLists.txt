cmake_minimum_required(VERSION 3.10)

project(pthread-embedded C)

add_library(pthread STATIC
    # Mutex
    pthread_mutex_unlock.c
    pthread_mutex_init.c
    pthread_mutex_destroy.c
    pthread_mutex_lock.c
    pthread_mutex_timedlock.c
    pthread_mutex_trylock.c
    # Mutex attributes
    pthread_mutexattr_destroy.c
    pthread_mutexattr_getkind_np.c
    pthread_mutexattr_getpshared.c
    pthread_mutexattr_gettype.c
    pthread_mutexattr_init.c
    pthread_mutexattr_setkind_np.c
    pthread_mutexattr_setpshared.c
    pthread_mutexattr_settype.c
    # Support
    pte_relmillisecs.c
    pte_mutex_check_need_init.c
    pte_threadDestroy.c
    pte_new.c
    pte_threadStart.c
    global.c
    pte_reuse.c
    pthread_init.c
    pthread_terminate.c
    # Thread
    create.c
    pthread_self.c
    pthread_equal.c
    pthread_join.c
    pthread_detach.c
    pte_detach.c
    pte_callUserDestroyRoutines.c
    pte_tkAssocDestroy.c
    pthread_kill.c
    pthread_sigmask.c
    pthread_atfork.c
    pthread_attr_destroy.c
    pthread_attr_getdetachstate.c
    pthread_attr_getinheritsched.c
    pthread_attr_getschedparam.c
    pthread_attr_getschedpolicy.c
    pthread_attr_getscope.c
    pthread_attr_getstackaddr.c
    pthread_attr_getstacksize.c
    pthread_attr_init.c
    pthread_attr_setdetachstate.c
    pthread_attr_setinheritsched.c
    pthread_attr_setschedparam.c
    pthread_attr_setschedpolicy.c
    pthread_attr_setscope.c
    pthread_attr_setstackaddr.c
    pthread_attr_setstacksize.c
    pthread_attr_getstack.c
    pthread_attr_setstack.c
    pthread_attr_getguardsize.c
    pthread_attr_setguardsize.c
    pte_is_attr.c
    pthread_exit.c
    pthread_getschedparam.c
    pthread_setschedparam.c
    sched_get_priority_max.c
    sched_get_priority_min.c
    # TLS
    pthread_key_create.c
    pthread_key_delete.c
    pthread_getspecific.c
    pthread_setspecific.c
    pte_tkAssocCreate.c
    # Misc
    sched_yield.c
    pthread_delay_np.c
    pthread_testcancel.c
    pte_throw.c
    cleanup.c
    pthread_once.c
    pthread_num_processors_np.c
    pte_getprocessors.c
    pte_spinlock_check_need_init.c
    pthread_timechange_handler_np.c
    pte_cond_check_need_init.c
    pthread_getconcurrency.c
    pthread_setconcurrency.c
    pte_cancellable_wait.c
    # Semaphore
    sem_close.c
    sem_destroy.c
    sem_getvalue.c
    sem_init.c
    sem_open.c
    sem_post.c
    sem_post_multiple.c
    sem_timedwait.c
    sem_trywait.c
    sem_unlink.c
    sem_wait.c
    # Barrier
    pthread_barrier_init.c
    pthread_barrier_destroy.c
    pthread_barrier_wait.c
    pthread_barrierattr_init.c
    pthread_barrierattr_destroy.c
    pthread_barrierattr_getpshared.c
    pthread_barrierattr_setpshared.c
    # Spin
    pthread_spin_destroy.c
    pthread_spin_init.c
    pthread_spin_lock.c
    pthread_spin_trylock.c
    pthread_spin_unlock.c
    # Condition variable
    pthread_cond_destroy.c
    pthread_cond_init.c
    pthread_cond_signal.c
    pthread_cond_wait.c
    pthread_condattr_destroy.c
    pthread_condattr_getpshared.c
    pthread_condattr_init.c
    pthread_condattr_setpshared.c
    pthread_condattr_getclock.c
    pthread_condattr_setclock.c
    # RWLock
    pthread_rwlock_init.c
    pthread_rwlock_destroy.c
    pthread_rwlock_rdlock.c
    pthread_rwlock_timedrdlock.c
    pthread_rwlock_timedwrlock.c
    pthread_rwlock_tryrdlock.c
    pthread_rwlock_trywrlock.c
    pthread_rwlock_unlock.c
    pthread_rwlock_wrlock.c
    pthread_rwlockattr_init.c
    pthread_rwlockattr_destroy.c
    pthread_rwlockattr_getpshared.c
    pthread_rwlockattr_setpshared.c
    pte_rwlock_check_need_init.c
    pte_rwlock_cancelwrwait.c
    # Cancel
    pthread_cancel.c
    pthread_setcanceltype.c
    pthread_setcancelstate.c
)

target_include_directories(pthread PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}
    ${CMAKE_CURRENT_SOURCE_DIR}/platform/ps2
    ${CMAKE_CURRENT_SOURCE_DIR}/platform/helper
)

# Install library
install(TARGETS pthread
    ARCHIVE DESTINATION lib
)

# Install headers
install(FILES platform/ps2/pte_types.h DESTINATION include)
install(FILES pthread_public.h DESTINATION include RENAME pthread.h)
install(FILES sched.h semaphore.h DESTINATION include)
install(FILES sys/_pthreadtypes.h sys/sched.h pte_generic_osal.h DESTINATION include/sys)
install(FILES bits/posix_opt.h DESTINATION include/bits)

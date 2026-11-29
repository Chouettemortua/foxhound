cmake_minimum_required(VERSION 3.25)
project(foxhound NONE)

find_program(CARGO_EXECUTABLE NAMES cargo REQUIRED)

set(FOXHOUND_CARGO_ENV "CARGO_TARGET_DIR=${CMAKE_BINARY_DIR}/cargo")

add_custom_target(foxhound-build ALL
    COMMAND "${CMAKE_COMMAND}" -E env "${FOXHOUND_CARGO_ENV}"
            "${CARGO_EXECUTABLE}" build --workspace --locked
    WORKING_DIRECTORY "${PROJECT_SOURCE_DIR}"
    USES_TERMINAL
    VERBATIM
)

function(foxhound_add_cargo_target target_name description)
    add_custom_target(${target_name}
        COMMAND "${CMAKE_COMMAND}" -E env "${FOXHOUND_CARGO_ENV}"
                "${CARGO_EXECUTABLE}" ${ARGN}
        WORKING_DIRECTORY "${PROJECT_SOURCE_DIR}"
        COMMENT "${description}"
        USES_TERMINAL
        VERBATIM
    )
endfunction()

foxhound_add_cargo_target(
    foxhound-clippy
    "Lint all workspace targets"
    clippy --workspace --all-targets --locked -- -D warnings
)

foxhound_add_cargo_target(
    foxhound-clippy-all-features
    "Lint all workspace targets and features"
    clippy --workspace --all-targets --all-features --locked -- -D warnings
)

foxhound_add_cargo_target(
    foxhound-policy
    "Check repository asset policy"
    run --quiet --locked --package xtask -- policy
)

include(CTest)
add_test(
    NAME foxhound-workspace
    COMMAND "${CMAKE_COMMAND}" -E env "${FOXHOUND_CARGO_ENV}"
            "${CARGO_EXECUTABLE}" test --workspace --locked
)

add_custom_target(foxhound-test
    COMMAND "${CMAKE_CTEST_COMMAND}" --test-dir "${CMAKE_BINARY_DIR}" --output-on-failure
    DEPENDS foxhound-build
    USES_TERMINAL
    VERBATIM
)

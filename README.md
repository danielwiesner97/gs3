const workshops = Array.from({ length: 10 }, (_, i) => Workshop ${i + 1});
const children = [];

function fillSelects() {
    ["w1","w2","w3","w4"].forEach(id => {
        const sel = document.getElementById(id);
        workshops.forEach(w => {
            const opt = document.createElement("option");
            opt.value = w;
            opt.text = w;
            sel.add(opt);
        });
    });
}
fillSelects();

function addChild() {
    const name = document.getElementById("name").value;
    const klasse = document.getElementById("klasse").value;
    const wishes = [
        w1.value, w2.value, w3.value, w4.value
    ];

    if (!name || !klasse) return alert("Name und Klasse eingeben!");

    children.push({
        name,
        klasse,
        wishes,
        assigned: []
    });

    document.getElementById("name").value = "";
    document.getElementById("klasse").value = "";
}

function shuffle(arr) {
    return arr.sort(() => Math.random() - 0.5);
}

function assignWorkshops() {
    const rounds = 3;
    const capacity = 14;

    const workshopSlots = Array.from({ length: rounds }, () => {
        const obj = {};
        workshops.forEach(w => obj[w] = []);
        return obj;
    });

    shuffle(children);

    for (let r = 0; r < rounds; r++) {
        children.forEach(child => {
            let assigned = false;

            for (let wish of child.wishes) {
                if (
                    workshopSlots[r][wish].length < capacity &&
                    !child.assigned.includes(wish)
                ) {
                    workshopSlots[r][wish].push(child);
                    child.assigned.push(wish);
                    assigned = true;
                    break;
                }
            }

            if (!assigned) {
                for (let w of workshops) {
                    if (
                        workshopSlots[r][w].length < capacity &&
                        !child.assigned.includes(w)
                    ) {
                        workshopSlots[r][w].push(child);
                        child.assigned.push(w);
                        break;
                    }
                }
            }
        });
    }

    renderResult(children);
}

function renderResult(children) {
    const table = document.getElementById("result");
    table.innerHTML = `
        <tr>
            <th>Name</th>
            <th>Klasse</th>
            <th>Runde 1</th>
            <th>Runde 2</th>
            <th>Runde 3</th>
        </tr>
    `;

    children.forEach(c => {
        const row = table.insertRow();
        row.insertCell().innerText = c.name;
        row.insertCell().innerText = c.klasse;
        row.insertCell().innerText = c.assigned[0] || "-";
        row.insertCell().innerText = c.assigned[1] || "-";
        row.insertCell().innerText = c.assigned[2] || "-";
    });
}

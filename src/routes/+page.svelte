<script lang="ts">
    import Button from "$lib/components/Button.svelte";
    import Logo from "$lib/components/Logo.svelte";
    import TextInput from "$lib/components/TextInput.svelte";

    let backgroundColor = "#FF4343";
    let foregroundColor = "#ffffff";

    const normalizeHex = (v: string) => {
        if (!v) return null;

        v = v.trim();

        if (v.startsWith("#")) v = v.slice(1);
        if (/^[0-9a-fA-F]{6}$/.test(v)) return "#" + v.toLowerCase();

        return null;
    };

    const serializeSvg = (): string | null => {
        const svg = document.querySelector("svg");
        if (!svg) return null;

        const serializer = new XMLSerializer();
        const svgStr = serializer.serializeToString(svg);
        const blob = new Blob([svgStr], { type: "image/svg+xml" });

        return URL.createObjectURL(blob);
    };

    const drawSvgToCanvas = (url: string, type: string) => {
        return new Promise<Blob | null>((resolve) => {
            const canvas = document.createElement("canvas");
            canvas.width = 750;
            canvas.height = 750;

            const ctx = canvas.getContext("2d");
            if (!ctx) return resolve(null);

            const img = new Image();
            img.onload = () => {
                ctx.drawImage(img, 0, 0);
                canvas.toBlob((blob) => resolve(blob), type);
            };
            img.src = url;
        });
    };

    const downloadSVG = async () => {
        const url = serializeSvg();
        if (!url) return;

        const link = document.createElement("a");
        link.href = url;
        link.download = "clack-avatar.svg";
        link.click();

        URL.revokeObjectURL(url);
    };

    const downloadPNG = async () => {
        const url = serializeSvg();
        if (!url) return;

        const blob = await drawSvgToCanvas(url, "image/png");
        if (!blob) return;

        const pngUrl = URL.createObjectURL(blob);
        const link = document.createElement("a");

        link.href = pngUrl;
        link.download = "clack-avatar.png";
        link.click();

        URL.revokeObjectURL(url);
        URL.revokeObjectURL(pngUrl);
    };

    const downloadJPEG = async () => {
        const url = serializeSvg();
        if (!url) return;

        const blob = await drawSvgToCanvas(url, "image/jpeg");
        if (!blob) return;

        const jpegUrl = URL.createObjectURL(blob);
        const link = document.createElement("a");

        link.href = jpegUrl;
        link.download = "clack-avatar.jpeg";
        link.click();

        URL.revokeObjectURL(url);
        URL.revokeObjectURL(jpegUrl);
    };
</script>

<div class="flex min-h-screen md:items-center md:justify-center">
    <div class="w-full max-w-5xl px-5 py-8">
        <h1 class="mb-4 text-center text-3xl font-bold text-surface-text md:mb-8 md:text-5xl">
            Clack Avatar Generator
        </h1>

        <main class="grid gap-5 sm:gap-6 md:gap-8 lg:grid-cols-2">
            <section class="space-y-8 rounded-lg bg-surface-soft p-5 sm:p-6 md:rounded-xl md:p-7">
                <div class="space-y-2">
                    <div>
                        <label class="font-bold text-surface-text" for="bg-color">
                            Background
                        </label>

                        <div class="mt-1.5 flex items-center gap-2">
                            <input
                                type="color"
                                id="bg-color"
                                bind:value={backgroundColor}
                                class="size-14"
                            />

                            <TextInput
                                bind:value={backgroundColor}
                                oninput={(e) => {
                                    const valid = normalizeHex(e.currentTarget.value);
                                    if (valid) backgroundColor = valid;
                                }}
                            />
                        </div>
                    </div>
                    <div>
                        <label class="font-bold text-surface-text" for="fg-color">
                            Foreground
                        </label>

                        <div class="mt-1.5 flex items-center gap-2">
                            <input
                                type="color"
                                id="fg-color"
                                bind:value={foregroundColor}
                                class="size-14"
                            />
                            <TextInput
                                bind:value={foregroundColor}
                                oninput={(e) => {
                                    const valid = normalizeHex(e.currentTarget.value);
                                    if (valid) foregroundColor = valid;
                                }}
                            />
                        </div>
                    </div>
                </div>

                <div>
                    <h3 class="mb-2 font-bold text-surface-text">Download As</h3>
                    <div class="flex flex-col gap-2">
                        <Button onclick={downloadSVG}>Download SVG</Button>
                        <Button onclick={downloadPNG}>Download PNG</Button>
                        <Button onclick={downloadJPEG}>Download JPEG</Button>
                    </div>
                </div>
            </section>

            <section class="rounded-lg bg-surface-soft p-5 sm:p-6 md:rounded-xl md:p-7">
                <Logo {backgroundColor} {foregroundColor} />
            </section>
        </main>
    </div>
</div>

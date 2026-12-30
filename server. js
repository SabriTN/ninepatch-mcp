
import express from "express";
import sharp from "sharp";
import { z } from "zod/v4";
import { timingSafeEqual } from "node:crypto";

import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";

import {
  StreamableHTTPServerTransport
} from "@modelcontextprotocol/sdk/server/streamableHttp.js";

const app = express();

app.use(express.json({ limit: "12mb" }));

// Authentication middleware
function authenticate(req, res, next) {
  const secret = process.env.MCP_API_KEY;
  const auth = req.headers.authorization || "";

  if (!secret) {
    return res.status(503).send("Server not configured");
  }

  const expected = Buffer.from(`Bearer ${secret}`);
  const received = Buffer.from(auth);

  if (
    expected.length !== received.length ||
    !timingSafeEqual(expected, received)
  ) {
    return res.status(401).send("Unauthorized");
  }

  next();
}

// Create MCP server
function createServer() {
  const server = new McpServer({
    name: "ninepatch-mcp",
    version: "1.0.0"
  });

  server.registerTool(
    "generate_nine_patch",
    {
      title: "Generate Android NinePatch",
      description:
        "Generate a valid Android .9.png image from a PNG image. Define horizontal and vertical stretch regions and content padding. Coordinates are zero-based and inclusive.",

      inputSchema: {
        imageBase64: z.string().min(1).max(8000000),

        horizontalStretchStart: z.number().int().min(0),
        horizontalStretchEnd: z.number().int().min(0),

        verticalStretchStart: z.number().int().min(0),
        verticalStretchEnd: z.number().int().min(0),

        contentLeft: z.number().int().min(0).default(0),
        contentRight: z.number().int().min(0).default(0),

        contentTop: z.number().int().min(0).default(0),
        contentBottom: z.number().int().min(0).default(0)
      }
    },

    async (args) => {
      try {
        const base64 = args.imageBase64.replace(
          /^data:image\/png;base64,/,
          ""
        );

        const input = Buffer.from(base64, "base64");

        if (!input.length || input.length > 6 * 1024 * 1024) {
          throw new Error("Invalid or oversized image.");
        }

        const { data, info } = await sharp(input, {
          limitInputPixels: 16777216
        })
          .ensureAlpha()
          .raw()
          .toBuffer({ resolveWithObject: true });

        const { width, height, channels } = info;

        if (
          channels !== 4 ||
          width < 1 ||
          height < 1 ||
          width > 4096 ||
          height > 4096
        ) {
          throw new Error("Unsupported image dimensions or format.");
        }

        const {
          horizontalStretchStart: hs,
          horizontalStretchEnd: he,
          verticalStretchStart: vs,
          verticalStretchEnd: ve,

          contentLeft: cl,
          contentRight: cr,
          contentTop: ct,
          contentBottom: cb
        } = args;

        if (
          hs > he || he >= width ||
          vs > ve || ve >= height ||
          cl + cr >= width ||
          ct + cb >= height
        ) {
          throw new Error("Invalid stretch or content coordinates.");
        }

        // Add the one-pixel NinePatch border
        const outWidth = width + 2;
        const outHeight = height + 2;

        const output = Buffer.alloc(
          outWidth * outHeight * 4
        );

        // Copy original image into the inner area
        for (let y = 0; y < height; y++) {
          for (let x = 0; x < width; x++) {
            const src = (y * width + x) * 4;
            const dst = ((y + 1) * outWidth + x + 1) * 4;

            data.copy(output, dst, src, src + 4);
          }
        }

        // Write an opaque black marker
        function blackPixel(x, y) {
          const i = (y * outWidth + x) * 4;

          output[i] = 0;
          output[i + 1] = 0;
          output[i + 2] = 0;
          output[i + 3] = 255;
        }

        // Top border: horizontal stretch region
        for (let x = hs + 1; x <= he + 1; x++) {
          blackPixel(x, 0);
        }

        // Left border: vertical stretch region
        for (let y = vs + 1; y <= ve + 1; y++) {
          blackPixel(0, y);
        }

        // Bottom border: horizontal content region
        for (let x = cl + 1; x <= width - cr; x++) {
          blackPixel(x, outHeight - 1);
        }

        // Right border: vertical content region
        for (let y = ct + 1; y <= height - cb; y++) {
          blackPixel(outWidth - 1, y);
        }

        // Export PNG
        const png = await sharp(output, {
          raw: {
            width: outWidth,
            height: outHeight,
            channels: 4
          }
        })
          .png()
          .toBuffer();

        return {
          content: [
            {
              type: "image",
              data: png.toString("base64"),
              mimeType: "image/png"
            },
            {
              type: "text",
              text: JSON.stringify({
                filename: "generated.9.png",
                width: outWidth,
                height: outHeight,
                format: "Android NinePatch PNG",
                imageBase64: png.toString("base64")
              })
            }
          ]
        };

      } catch (error) {
        return {
          content: [
            {
              type: "text",
              text: error.message
            }
          ],
          isError: true
        };
      }
    }
  );

  return server;
}

// Health check
app.get("/", (req, res) => {
  res.status(200).send("NinePatch MCP server is running.");
});

// Protected MCP endpoint
app.post("/mcp", authenticate, async (req, res) => {
  const server = createServer();

  try {
    const transport = new StreamableHTTPServerTransport({
      sessionIdGenerator: undefined
    });

    await server.connect(transport);

    res.on("close", () => {
      transport.close();
      server.close();
    });

    await transport.handleRequest(req, res, req.body);

  } catch (error) {
    console.error("MCP error:", error);

    if (!res.headersSent) {
      res.status(500).json({
        error: "MCP request failed."
      });
    }
  }
});

// Start server
const PORT = process.env.PORT || 10000;

app.listen(PORT, "0.0.0.0", () => {
  console.log(`NinePatch MCP running on port ${PORT}`);
});

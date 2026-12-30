# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T16:08:02.019510+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.019` n `13`; crypto_alt avg `-0.2305` n `240`; crypto_major avg `-0.2113` n `8`; equity avg `-0.2478` n `206`; fx avg `-0.0226` n `6`; index avg `-0.023` n `27`; metal avg `-0.0773` n `21`; unknown avg `1.7627` n `1460`
- 1h: commodity avg `-0.0412` n `13`; crypto_alt avg `-0.6617` n `240`; crypto_major avg `-0.639` n `8`; equity avg `-0.7216` n `206`; fx avg `0.0027` n `6`; index avg `-0.076` n `27`; metal avg `-0.1845` n `21`; unknown avg `7.0739` n `1462`
- 4h: commodity avg `-0.1049` n `13`; crypto_alt avg `-0.3382` n `240`; crypto_major avg `-0.4299` n `8`; equity avg `-0.9914` n `206`; fx avg `0.0257` n `6`; index avg `-0.1329` n `27`; metal avg `0.0652` n `21`; unknown avg `4.4526` n `1464`
- 24h: commodity avg `-0.8764` n `13`; crypto_alt avg `2.0254` n `240`; crypto_major avg `0.1855` n `8`; equity avg `-1.2979` n `206`; fx avg `-0.1296` n `6`; index avg `-0.1079` n `27`; metal avg `-0.3425` n `21`; unknown avg `0.9794` n `1070`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1705`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1573`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1189`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1135`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1097`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0999`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.091`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0861`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.0846`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0811`, n `668`, weak_sample_signal
